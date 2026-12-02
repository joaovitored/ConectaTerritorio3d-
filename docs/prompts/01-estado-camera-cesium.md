# Prompt 01  Gerenciamento de Estado da Câmera e Renderização (CesiumJS)

## Contexto e Objetivo
Evitar que a câmera do globo 3D resete para a visão global toda vez que a interface dispara uma re-renderização (`render()`) ou finaliza o carregamento assíncrono das camadas GeoJSON.

## Versão 1 (Inicial  Descartada)
> "Implemente a busca por região no mapa CesiumJS para que, ao pesquisar um município ou coordenada, a câmera navegue até o local selecionado."

**Resultado:** Gerou chamada direta de `cesiumViewer.camera.flyTo()` dentro do handler de clique antes/depois do `render()`, fazendo o estado se perder na reconstrução do DOM.

## Versão 2 (Refinada  Em Produção)
> "Refatore a navegação do CesiumJS criando um objeto de estado persistente `mapCameraState` (`lat`, `lon`, `height`, `hasCustomView`). No `initCesiumExplore()`, se `hasCustomView` for verdadeiro, posicione a câmera usando `mapCameraState` e ignore o `zoomTo` automático do `territoryDataSource`. O evento de busca deve apenas atualizar esse estado e chamar `render()`."

**Validação:** Testado com alternância de abas e buscas consecutivas; a câmera e os indicadores de coordenadas permanecem sincronizados.
