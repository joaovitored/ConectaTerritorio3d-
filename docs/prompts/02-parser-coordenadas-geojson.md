# Prompt 02  Parser de Coordenadas e Normalização Geoespacial

## Contexto e Objetivo
Permitir busca direta por coordenadas geográficas digitadas pelo usuário (`lat, lon`) garantindo compatibilidade com o padrão GeoJSON (`[lon, lat]`) e com a API `Cesium.Cartesian3.fromDegrees`.

## Versão 1 (Inicial — Descartada)
> "Crie uma expressão regular para capturar coordenadas digitadas no campo de busca e centralizar o mapa CesiumJS nesse ponto."

**Resultado:** Não tratava a inversão de eixos entre entrada humana (`lat, lon`) e assinatura do Cesium (`lon, lat`), além de aceitar valores sem sinal negativo no hemisfério sul sem alerta.

## Versão 2 (Refinada  Em Produção)
> "Crie um parser determinístico via regex para capturar pares decimais `latitude, longitude` no campo de busca. Mapeie explicitamente o primeiro grupo para `lat` e o segundo para `lon`, passando na ordem `(lon, lat, height)` em `Cesium.Cartesian3.fromDegrees`. Na leitura do `territoryGeojsonCache`, mapeie `coords[0]` como `lon` e `coords[1]` como `lat`. Exiba confirmação visual com 4 casas decimais."

**Validação:** Validado com coordenadas reais de Recife (`-8.0476, -34.8770`), Escada/PE (`-8.3589, -35.2240`) e Aracaju/SE (`-10.9472, -37.0731`).
