# TccPosGradua-o

**Análise comparativa de desempenho e consumo de recursos: ambientes Host, VM e Container**

Trabalho de Conclusão de Curso (TCC II) do curso de Engenharia de Software da Faculdade Donaduzzi, em Toledo - PR. O estudo compara o desempenho e o consumo de recursos de uma mesma aplicação web executada em três ambientes: Host Nativo, Máquina Virtual (VM) e Container Docker.

## Objetivo

Avaliar, sob uma carga HTTP padronizada, como variam throughput, latência, CPU, memória RAM, tráfego de rede e sucesso das requisições entre os três ambientes.

## Metodologia

- **Abordagem:** quantitativa, experimental e comparativa.
- **Plataforma:** um único MacBook Pro M5 (16 GB de memória unificada, SSD de 512 GB).
- **Ambientes:**
  - Host Nativo: macOS ARM64.
  - Máquina Virtual: Ubuntu ARM64 no Parallels Desktop (limite de 8 GB de RAM).
  - Container: Docker Desktop executando containers Linux no macOS (limite de 8 GB de RAM).
- **Aplicação:** web, em HTML, CSS e JavaScript, com o mesmo código nos três ambientes.
- **Carga:** gerada com k6, com 50 usuários virtuais e 27.840 requisições por rodada.
- **Repetições:** cinco rodadas por ambiente, totalizando 15 rodadas.
- **Monitoramento:** Prometheus e Grafana.

## Resultados principais

| Indicador | Host Nativo | VM | Container |
|---|---:|---:|---:|
| Duração média da rodada (s) | 120,0 | 140,6 | 125,9 |
| Throughput (req/s) | 232 | 198 | 221 |
| Latência média (ms) | 13,1 | 16,5 | 13,9 |
| Latência P95 (ms) | 18,2 | 23,4 | 19,5 |
| Latência P99 (ms) | 24,1 | 31,8 | 26,0 |
| CPU da aplicação (%) | 28,4 | 32,1 | 29,1 |
| Memória da aplicação (MB) | 142 | 156 | 145 |
| Rede média (MB/s) | 3,5 | 3,0 | 3,3 |
| Respostas HTTP 200 | 100% | 100% | 100% |

Nas condições avaliadas, o Container ficou mais próximo do Host Nativo, enquanto a VM apresentou a maior diferença de desempenho.

## Limitações

Os resultados valem apenas para o equipamento, a aplicação e a carga testados. Entre os limites do estudo:

- um único equipamento e uma única aplicação;
- gerador de carga e monitoramento executados no mesmo computador;
- no macOS, o Docker Desktop executa containers sobre uma VM Linux, então o cenário de container também envolve virtualização;
- número reduzido de rodadas, sem testes de significância estatística;
- medidas de memória de escopos diferentes (aplicação, SO, cgroup, host) que não devem ser comparadas diretamente.

## Estrutura do repositório

> Ajuste esta seção conforme os arquivos que estiverem no repositório.

```
tccii-latex/
├── main.tex             # Artigo completo
├── referencias.bib      # Referências bibliográficas
├── sbc-template.sty     # Estilo do template SBC
├── sbc.bst              # Estilo de bibliografia SBC
├── README.md
└── PENDENCIAS.md        # Dados a confirmar antes da versão final
```

## Como compilar o artigo

É necessária uma distribuição LaTeX completa (por exemplo, TeX Live), com os pacotes `babel` para português e `tikz`.

```sh
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Ou, com `latexmk`:

```sh
latexmk -pdf main.tex
```

O artigo deve ter entre 10 e 12 páginas, incluindo as referências, conforme as orientações do TCC II.

## Pendências

Os dados que ainda precisam de confirmação (versões dos softwares, parâmetros do k6, dados brutos das rodadas, método de medição de memória, entre outros) estão listados em [`PENDENCIAS.md`](PENDENCIAS.md).

## Autores

- Willian Gonçalves Rodrigues Torrente
- Willian Mendonça
- Fabiane Sorbar

> Confirme a lista de autores e a orientação antes de publicar.

## Licença

Defina a licença do repositório (por exemplo, CC BY 4.0 para o texto ou MIT para código auxiliar).
