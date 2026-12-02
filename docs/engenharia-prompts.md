# Engenharia de Prompt e Uso de IA no Desenvolvimento

## 1. Papel da Inteligência Artificial na Arquitetura do Projeto
O **Conecta Território 3D** é uma aplicação web de visualização e exploração territorial construída sobre **CesiumJS**, JavaScript modular e camadas **GeoJSON**. 

Neste MVP, **não há modelos de IA executando em tempo de produção no backend ou no cliente**. A Inteligência Artificial Generativa (LLMs) foi empregada estrategicamente como **copiloto de engenharia de software**, atuando em:
* Prototipação e refatoração de lógica de visualização 3D (ciclo de vida do `Cesium.Viewer` e controle de câmera).
* Elaboração de expressões regulares e normalização de coordenadas geoespaciais (`lat/lon` vs. GeoJSON `lon/lat`).
* Diagnóstico de bugs de estado durante re-renderizações da interface e estruturação da documentação técnica.

---

## 2. Metodologia e Padrões de Engenharia de Prompt
Para evitar código genérico ou incompatível com a arquitetura existente, a equipe adotou quatro diretrizes nas interações com a IA:

1. **Delimitação Explícita de Contexto e Estado:** Em vez de pedir componentes isolados, os prompts passaram a especificar o ciclo de vida da aplicação (ex.: impacto da função global `render()` na recriação do DOM).
2. **Restrições de Contrato e Tipos de Dados:** Especificação explícita da ordem dos eixos geográficos (`latitude, longitude` na entrada do usuário vs. `longitude, latitude` no GeoJSON e no `Cesium.Cartesian3.fromDegrees`).
3. **Iteração Incremental (Prompt -> Teste -> Refinamento):** Nenhuma saída gerada foi incorporada sem teste funcional no navegador; falhas de comportamento geraram novas versões documentadas dos prompts.
4. **Separação entre Lógica Determinística e Assistência de IA:** Validações críticas (regex de coordenadas, cache local de GeoJSON e travas de zoom) foram implementadas de forma determinística no cliente, eliminando dependência de chamadas externas ou custos variáveis de API em execução.

---

## 3. Rastreabilidade e Versionamento
Os prompts principais utilizados na construção e estabilização do módulo de mapa estão versionados e acompanhados de suas iterações na pasta [`docs/prompts/`](prompts/):
* [`01-estado-camera-cesium.md`](prompts/01-estado-camera-cesium.md)  Persistência de visualização (`mapCameraState`) entre ciclos de renderização.
* [`02-parser-coordenadas-geojson.md`](prompts/02-parser-coordenadas-geojson.md)  Captura determinística de coordenadas e alinhamento de eixos com GeoJSON/CesiumJS.

Os casos em que as primeiras versões dos prompts falharam  e as correções aplicadas  estão detalhados em [`docs/prompts-falhos.md`](prompts-falhos.md).

---

## 4. Critérios de Validação e Qualidade
Todo código gerado ou refatorado com apoio de IA passou por três etapas de verificação antes do merge:
* **Inspeção de Código:** Revisão manual de escopo de variáveis, limpeza de listeners e ausência de vazamento de instâncias do `Cesium.Viewer`.
* **Testes Geoespaciais Reais:** Conferência visual no globo 3D com coordenadas conhecidas da região Nordeste (Recife/PE, Escada/PE e Aracaju/SE).
* **Consistência de Interface:** Verificação de sincronia entre a posição da câmera, o painel *Área selecionada* e os indicadores numéricos de latitude/longitude.
