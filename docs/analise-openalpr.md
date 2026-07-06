# Análise: OpenALPR × Controfy LPR

> Avaliação do repositório [openalpr/openalpr](https://github.com/openalpr/openalpr) para identificar o que pode (e o que não pode) ser aproveitado no Controfy LPR.
>
> **Data:** julho/2026 · **Autor:** análise técnica MTech Soluções

---

## Resumo executivo

**Recomendação: não integrar código do OpenALPR.** Dois motivos eliminatórios:

1. **Licença AGPLv3** — incompatível com produto proprietário. Qualquer linkagem (estática, dinâmica ou via bindings) obrigaria a abrir o código-fonte do Controfy LPR, inclusive para uso via rede (cláusula específica da AGPL). A única alternativa seria a licença comercial da Rekor (que adquiriu o OpenALPR), com custo recorrente.
2. **Projeto abandonado e tecnologicamente obsoleto** — último release relevante é o v2.3.0 (julho/2016). A stack é visão computacional clássica (OpenCV 2.4 + Tesseract 3, detecção por cascatas LBP), sem deep learning. A precisão é significativamente inferior aos pipelines modernos baseados em redes neurais (detecção YOLO/ONNX + OCR neural) que o Controfy já utiliza — os builds CUDA do nosso instalador não teriam nenhum ganho com o OpenALPR, que nem usa GPU.

**O que vale aproveitar são os conceitos** de pós-processamento e arquitetura (seção 4), reimplementados por nós — formatos de placa e técnicas são fatos/ideias públicas, não cobertos pela AGPL.

---

## 1. O que é o OpenALPR

Biblioteca C++ de reconhecimento automático de placas (ALPR/ANPR), criada por Matt Hill em 2013 e adquirida pela Rekor em 2019 (que descontinuou a versão open source).

**Pipeline (clássico, sem deep learning):**

| Estágio | Técnica |
|---|---|
| Detecção da placa | Cascatas LBP (OpenCV 2.4) |
| Binarização | Wolf-Jolion / Sauvola |
| Análise de caracteres | Contornos e heurísticas geométricas |
| Deskew / bordas | Transformada de Hough + prewarp configurável |
| OCR | Tesseract 3.0.4 com fontes treinadas por região |
| Pós-processamento | Validação dos top-N contra padrões regionais de placa |

**Formas de integração:** CLI (`alpr`), biblioteca C/C++, bindings (C#, Java, Python, Node.js, Go) e daemon (`alprd`) que consome streams MJPEG e publica resultados via beanstalkd/HTTP.

## 2. Licença: o bloqueador

- **AGPLv3**: copyleft forte com cláusula de rede. Distribuir o Controfy linkado ao OpenALPR (ou aos seus `runtime_data`, que são cobertos pela mesma licença) exige disponibilizar todo o código-fonte derivado ao cliente.
- Não há como isolar via processo separado com segurança jurídica confortável: mesmo o uso do binário `alpr` como subprocesso mantém a obrigação de fornecer o fonte *do OpenALPR*, e a interpretação de "obra derivada" em integração acoplada é zona cinzenta que nenhum produto comercial fechado deveria assumir.
- A via comercial existe (Rekor Scout), mas é um produto/serviço concorrente, não uma biblioteca para embutir.

## 3. Suporte a placas brasileiras: desatualizado

O OpenALPR tem configuração para o Brasil (`runtime_data/config/br.conf` + `runtime_data/postprocess/br.patterns`), mas:

- O `br.patterns` cobre **apenas o formato antigo** `LLL-NNNN` (`@@@####`), organizado por faixas de série por estado (ex.: `ac MZ[N-Z]####` para o Acre) — mapeamento de séries que **deixou de existir com o padrão Mercosul**.
- **Não há suporte ao padrão Mercosul** (`LLLNLNN`, ex.: `BRA1E23`), adotado a partir de 2018 — o projeto morreu antes.
- As fontes Tesseract treinadas para o Brasil usam a tipografia antiga (Mandatory), não a FE-Schrift do padrão Mercosul.

Ou seja: mesmo ignorando a licença, o suporte BR do OpenALPR exigiria retreinamento e reescrita dos padrões.

## 4. O que aproveitar (conceitos, reimplementados por nós)

Estas técnicas do OpenALPR são boas ideias independentes da implementação, e podem ser incorporadas ao motor do Controfy sem tocar em código AGPL:

### 4.1 Validação e re-ranking por padrão de placa (maior ganho)

O OpenALPR não devolve só o melhor palpite do OCR: gera os **top-N candidatos com confiança** e **re-ranqueia** privilegiando os que casam com um padrão sintático regional. Para o Brasil, hoje, os padrões relevantes são:

```
antigo:    @@@####    (3 letras + 4 dígitos)
mercosul:  @@@#@##    (3 letras + dígito + letra + 2 dígitos)
```

Se o OCR lê `BRA1E23` com baixa confiança no 5º caractere, um candidato `BRA1É23`/`BRA1B23` que case com `@@@#@##` deve ganhar prioridade sobre um que não case. Isso reduz erro final sem tocar no modelo.

### 4.2 Desambiguação por posição

Confusões clássicas de OCR (`O↔0`, `I↔1`, `B↔8`, `S↔5`, `Z↔2`, `G↔6`) podem ser resolvidas deterministicamente pela **posição do caractere no padrão**: na 4ª posição de uma placa Mercosul só cabe dígito (`O`→`0`); nas 3 primeiras, só letra (`0`→`O`, `1`→`I`). O OpenALPR faz isso no pós-processamento; é barato e de alto impacto em placas sujas/desgastadas.

### 4.3 Prewarp / calibração de perspectiva por câmera

O OpenALPR permite configurar por câmera uma transformação de perspectiva (`prewarp`) calibrada uma única vez na instalação, corrigindo o ângulo de montagem antes da detecção. Para câmeras fixas de portaria/estacionamento (caso típico do Controfy), isso melhora tanto a detecção quanto o OCR. Vale expor calibração equivalente na configuração de câmera do Controfy, se ainda não houver.

### 4.4 Ideias de arquitetura do `alprd`

- **Agrupamento temporal**: consolidar N leituras da mesma placa em frames consecutivos numa única "passagem" com a placa de maior confiança agregada — essencial para não gravar 15 eventos duplicados por veículo.
- **Fila desacoplada**: o daemon separa captura → reconhecimento → publicação com filas, degradando de forma controlada sob carga.
- **Top-N na API**: expor os candidatos alternativos com confiança permite que a camada de negócio (ex.: matching contra lista de veículos cadastrados no PostgreSQL) faça *fuzzy matching* — casar `ABC1D23` lido com `ABC1O23` cadastrado usando os candidatos, não só a melhor leitura.

### 4.5 Benchmark

A metodologia de avaliação do OpenALPR (dataset rotulado + medição de taxa de acerto por caractere e por placa) é um bom modelo. Para o Brasil existe o dataset público **RodoSol-ALPR** (20 mil imagens, placas antigas e Mercosul, carros e motos) — útil para medir e regredir a precisão do motor do Controfy a cada release.

## 5. Alternativas open source com licença permissiva

Se a intenção era buscar componentes prontos, estas opções modernas são compatíveis com produto comercial:

| Projeto | Licença | Stack | Observação |
|---|---|---|---|
| [fast-alpr](https://github.com/ankandrew/fast-alpr) | MIT | Python, ONNX Runtime (CPU/CUDA/OpenVINO/DirectML) | Ativo (v0.4.0 em mar/2026); junta detecção + OCR |
| [fast-plate-ocr](https://github.com/ankandrew/fast-plate-ocr) | MIT | ONNX, modelos leves de OCR de placa | Modelos treinados com placas latino-americanas, incl. Mercosul |
| [open-image-models](https://github.com/ankandrew/open-image-models) | MIT | Detectores de placa pré-treinados (YOLO→ONNX) | Usado pelo fast-alpr |
| RodoSol-ALPR (dataset) | uso em pesquisa* | 20k imagens BR (antigo + Mercosul) | *verificar termos para uso comercial em treino |

Mesmo que o Controfy já tenha motor próprio, os modelos ONNX MIT servem como referência de arquitetura/benchmark, e o par detecção+OCR pode servir de fallback CPU.

## 6. Recomendação final

| Item | Decisão |
|---|---|
| Integrar código/biblioteca OpenALPR | ❌ Não — AGPL + obsoleto |
| Licença comercial Rekor | ❌ Não se justifica — o Controfy já tem motor próprio superior (DL/CUDA) |
| Re-ranking top-N por padrão de placa (antigo + Mercosul) | ✅ Implementar no pós-processamento do Controfy |
| Desambiguação O↔0/I↔1/etc. por posição | ✅ Implementar (baixo custo, alto impacto) |
| Calibração de perspectiva por câmera | ✅ Avaliar se já existe; se não, adicionar à config de câmera |
| Agrupamento temporal de leituras + fuzzy matching com top-N | ✅ Avaliar no fluxo de eventos/matching |
| Benchmark com dataset RodoSol-ALPR | ✅ Adotar como regressão de precisão por release |
| Componentes MIT (fast-alpr / fast-plate-ocr) | 🔶 Opcional — referência ou fallback CPU |

### Próximo passo

Validar cada item ✅ contra o código real do motor (repositório `mtechsolucoes/lpr`) para confirmar o que já existe e apontar exatamente onde cada melhoria se encaixa.
