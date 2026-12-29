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

