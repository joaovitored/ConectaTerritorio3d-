# Registro de Prompts que Falharam e Ajustes de Engenharia

Este documento apresenta dois exemplos reais de falhas ocorridas durante o desenvolvimento assistido por IA da interface de exploração territorial (CesiumJS), detalhando a causa raiz, a correção aplicada e o método de validação adotado pela equipe.

---

## Caso 1: Perda de Estado da Câmera Após Re-renderização da Interface

### Prompt / Solicitação Inicial
> *"Implemente a busca por região no mapa CesiumJS para que, ao pesquisar um município ou coordenada, a câmera navegue até o local selecionado."*

### Falha Observada
O código gerado executava `cesiumViewer.camera.flyTo(...)` diretamente dentro do evento de clique do botão de pesquisa (`data-action="search-region"`), logo após chamar a função global `render()`. Como o `render()` reconstruía o DOM do container e reinicializava o `initCesiumExplore()`, a instância anterior do visualizador era descartada e o carregamento assíncrono do GeoJSON executava `zoomTo(territoryDataSource)` por cima, sobrescrevendo o destino pesquisado e devolvendo a câmera para a visão padrão.

### Ajuste Realizado
Refatoração do fluxo em dois passos:
1. **Estado persistente de câmera (`mapCameraState`):** criação de um objeto centralizado armazenando `lat`, `lon`, `height` e a flag booleana `hasCustomView`.
2. **Renderização condicional:** ajuste no `initCesiumExplore()` para priorizar `mapCameraState` sempre que `hasCustomView === true`, bloqueando o `zoomTo` automático dos polígonos da API. O handler de busca passou apenas a atualizar `mapCameraState` e disparar `render()`.

### Validação do Output
* **Teste funcional:** pesquisa de múltiplas coordenadas e alternância entre abas/ações que disparam `render()`.
* **Critério de aceite:** a câmera permaneceu fixada exatamente nas coordenadas pesquisadas e os indicadores visuais da interface (`.map-coordinates` e painel *Área selecionada*) refletiram o mesmo estado sem resetar.

---

## Caso 2: Inversão de Eixos Geográficos (`lat, lon` vs. `lon, lat`) e Hemisfério

### Prompt / Solicitação Inicial
> *"Crie uma expressão regular para capturar coordenadas digitadas no campo de busca e centralizar o mapa CesiumJS nesse ponto."*

### Falha Observada
O modelo gerou a captura sem explicitar a diferença de convenção entre a entrada humana e as bibliotecas geoespaciais:
* Usuários digitam coordenadas no padrão **`latitude, longitude`** (ex.: `-8.3589, -35.2240` para Escada/PE).
* O padrão **GeoJSON** (`territoryGeojsonCache`) e a assinatura **`Cesium.Cartesian3.fromDegrees(lon, lat, height)`** exigem **`longitude, latitude`**.

Além disso, entradas sem o sinal negativo na latitude (ex.: `8.0476, -34.8770`) eram aceitas silenciosamente e posicionavam a câmera no hemisfério norte (meio do Oceano Atlântico).

### Ajuste Realizado
1. **Separação explícita de mapeamento:** no parser de busca por texto (`coordMatch`), o primeiro grupo capturado foi atribuído explicitamente a `lat` e o segundo a `lon`; já na leitura do cache GeoJSON, `firstCoord[0]` foi mapeado para `lon` e `firstCoord[1]` para `lat`.
2. **Padronização na chamada Cesium:** passagem explícita na ordem `(mapCameraState.lon, mapCameraState.lat, mapCameraState.height)` em `fromDegrees`.
3. **Feedback imediato:** exibição de *toast* confirmando o par `lat, lon` formatado com 4 casas decimais para inspeção visual instantânea.

### Validação do Output
* **Teste com pontos reais:** validação cruzada utilizando coordenadas conhecidas da região Nordeste — Recife (`-8.0476, -34.8770`), Escada/PE (`-8.3589, -35.2240`) e Aracaju/SE (`-10.9472, -37.0731`).
* **Critério de aceite:** enquadramento visual confirmado sobre cada município no globo 3D e coerência entre o ponto exibido no mapa e os valores numéricos mostrados na interface.