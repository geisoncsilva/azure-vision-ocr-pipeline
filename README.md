# 🔍 Extração Inteligente de Textos e Análise Documental com Azure AI Vision

## Visão geral e objetivo

Este projeto demonstra a extração de texto e de campos relevantes de imagens não estruturadas usando o Azure AI Vision Studio e a operação **Read**. O fluxo transforma etiquetas logísticas, notas fiscais e sinalizações industriais em resultados textuais e estruturas JSON que podem alimentar pipelines de dados, processos de validação e sistemas de negócio.

Os arquivos em `output/` organizam o conteúdo reconhecido em texto simples (`.txt`) e em JSON com blocos, linhas, palavras, scores de confiança e, quando aplicável, coordenadas espaciais (`boundingPolygon`).

## Arquitetura e fluxo

```text
+-------------------+       +-----------------------------------+       +-------------------------------+
| /inputs           | ----> | Azure AI Vision Studio            | ----> | /output                       |
| imagens .jpg      |       | Read API: OCR e localização textual|      | arquivos .txt e .json         |
+-------------------+       +-----------------------------------+       +-------------------------------+
```

O fluxo lógico recebe as imagens de `inputs/`, submete-as ao reconhecimento de texto e organiza os resultados em arquivos de saída por documento.

## Resultados extraídos

| Etiqueta logística | Nota fiscal de serviço | Placa de segurança industrial |
|---|---|---|
| ![Etiqueta](inputs/01_etiqueta_logistica.jpg) | ![Nota Fiscal](inputs/02_nota_fiscal_servico.jpg) | ![Placa Industrial](inputs/03_placa_seguranca_industrial.jpg) |
| **Campos:** transportadora, destinatário, endereço, rastreio, peso e prioridade.<br>**Confiança média:** 99,29%.<br>[Texto](output/01_etiqueta_logistica_texto.txt) · [JSON](output/01_etiqueta_logistica_ocr.json) | **Campos:** número da NFS-e, CNPJ, valor total e código de verificação.<br>**Confiança média:** 99,33%.<br>[Texto](output/02_nota_fiscal_servico_texto.txt) · [JSON](output/02_nota_fiscal_servico_ocr.json) | **Campos:** área de operação, EPIs obrigatórios e limite de velocidade de 10 km/h.<br>**Confiança média:** 99,52%.<br>[Texto](output/03_placa_seguranca_industrial_texto.txt) · [JSON](output/03_placa_seguranca_industrial_ocr.json) |

As médias são calculadas sobre os scores de confiança das palavras registrados nos arquivos JSON. A imagem da nota fiscal está disponível em `inputs/02_nota_fiscal_servico.jpg`.

## Insights técnicos e aprendizados

- **Resiliência visual:** o reconhecimento de texto é aplicável a imagens com ruídos visuais, texturas de fundo como papelão e metal e tipografias distintas.
- **Coordenadas espaciais:** `boundingPolygon` preserva a localização do texto na imagem e permite extração ancorada por layout, validação de regiões e associação entre campos.
- **Integração com dados:** a estrutura JSON pode ser consumida por etapas ETL/ELT para normalização, validação e carga em sistemas analíticos ou operacionais.

## Próximos passos

1. Automatizar o processamento em lote com o SDK do Azure AI Vision para Python.
2. Persistir os campos extraídos em um banco de dados relacional PostgreSQL.
3. Adicionar classificação semântica com LLMs para categorizar documentos e enriquecer os dados extraídos.
