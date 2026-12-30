# Análise e Curadoria da Base CODE-15%

Projeto destinado à exploração, análise de integridade e curadoria
dos sinais eletrocardiográficos da base CODE-15%, disponibilizada
no Zenodo.

## Base de dados

- 345.779 exames eletrocardiográficos.
- 233.770 pacientes.
- 18 partições.
- 12 derivações por exame.
- 4.096 amostras por derivação.
- Frequência de amostragem de 400 Hz.

Fonte: https://zenodo.org/records/4916206

## Estrutura do projeto

| Arquivo | Descrição |
|---|---|
| index_0.ipynb até index_17.ipynb | Exploração e curadoria de cada partição |
| exams.csv | Metadados dos exames |
| exams_partX/ | Sinais originais em formato HDF5 |
| base_curada_partX/ | Resultados gerados pela curadoria |

## Dependências

```bash
pip install pandas numpy h5py matplotlib

```

<img width="239" height="584" alt="image" src="https://github.com/user-attachments/assets/a26b1923-86fc-452c-b238-877b420cc513" />

## Disponibilidade dos arquivos originais

Os arquivos de exames eletrocardiográficos, organizados nas 18
partições (`exams_part0` a `exams_part17`), foram baixados
individualmente do repositório oficial da base CODE-15% no Zenodo:

https://zenodo.org/records/4916206

Por se tratarem de arquivos originais disponibilizados publicamente
na fonte oficial, não foram incluídos nos commits deste repositório.

Para reproduzir as análises e os procedimentos de curadoria,
é necessário realizar o download das respectivas partições e
organizá-las conforme a estrutura de diretórios apresentada acima.

Este repositório tem como finalidade disponibilizar os códigos
de exploração, análise e curadoria da base, sem redistribuir
os arquivos originais dos exames.


### Estrutura dos arquivos após a curadoria

<img width="289" height="475" alt="image" src="https://github.com/user-attachments/assets/705ecaa8-b728-4c1e-b076-592d2ae1a7f5" />


Utilizando a pasta `base_curada_part0` como exemplo, são gerados três arquivos:

| Arquivo | Descrição |
|---|---|
| `auditoria_curadoria.csv` | Registro dos exames mantidos e descartados, derivações ausentes, valores inválidos e motivos de exclusão. |
| `exams_part0_curado.csv` | Metadados dos exames aprovados e índices de localização dos sinais eletrocardiográficos. |
| `exams_part0_curado.hdf5` | Sinais eletrocardiográficos dos exames aprovados, contendo 12 derivações e 4.096 amostras por derivação. |

Essa estrutura é replicada nas 18 partições, de `base_curada_part0` até `base_curada_part17`.

## Consolidação da base curada

<img width="317" height="81" alt="image" src="https://github.com/user-attachments/assets/0cfe0f9d-df3c-4741-affa-a8e72a1ecb52" />


Após a curadoria individual das 18 partições, foi realizada a 
unificação dos metadados, sinais eletrocardiográficos e registros 
de auditoria por meio do notebook `index_18_corrigido.ipynb`.

### Estrutura da pasta `base_unificada`

| Arquivo | Descrição |
|---|---|
| `auditoria_unificada.csv` | Consolidação dos registros de auditoria das 18 partições, incluindo exames mantidos, descartados e motivos de exclusão. |
| `exams_unificado.csv` | Metadados dos 344.006 exames mantidos, com índices globais e informações de rastreabilidade. |
| `exams_unificado.hdf5` | Armazenamento físico dos sinais eletrocardiográficos das 18 partições, utilizando compressão sem perdas. |

### Características da base unificada

| Característica | Quantidade |
|---|---:|
| Partições consolidadas | 18 |
| Registros analisados | 345.797 |
| Exames mantidos | 344.006 |
| Registros descartados | 1.791 |
| Pacientes identificados | 233.032 |
| Derivações por exame | 12 |
| Amostras por derivação | 4.096 |
| Frequência de amostragem | 400 Hz |
| Tamanho do HDF5 unificado | 43,05 GB |

A consolidação preserva os valores dos sinais e a rastreabilidade 
entre os arquivos CSV e HDF5. Todos os sinais unificados foram 
comparados integralmente com as respectivas partições curadas.

O HDF5 resultante é independente dos arquivos de origem, 
não utilizando referências virtuais.

