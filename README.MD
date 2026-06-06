# CONVERSOR DE ARQUIVOS PARA BALANCAS SYSTEL

Coleção de três utilitários de linha de comando que convertem arquivos proprietários de
balanças/PDVs para o formato aceito pelo SUITE NEO (SYSTEL MGV7), incluindo tabela
nutricional no padrão RDC-429.

---

## Subprojetos

### MGV-PARA-SYSTEL
Converte arquivos MGV6 (`itensmgv.txt`, `txinfo.txt`, `infnutri.txt`) para o formato
MGV7 do SUITE NEO.

**Entradas esperadas** (pasta pai do executável):

| Arquivo | Descrição |
|---------|-----------|
| `../itensmgv.txt` ou `.bak` | Cadastro de itens MGV6 (posicional, 147 chars/linha) |
| `../txinfo.txt` ou `.bak` | Receitas vinculadas aos itens |
| `../infnutri.txt` ou `.bak` | Tabela nutricional RDC-429 (45 ou 110 chars/linha) |

**Saídas:** `itensSystel.txt`, `receitasSystel.txt`, `nutriSystel.txt`

---

### FILIZOLA-PARA-SYSTEL
Converte arquivos CADTXT do sistema Filizola para o formato MGV7 do SUITE NEO.

**Entradas esperadas:**

| Arquivo | Descrição |
|---------|-----------|
| `../cadtxt.txt` | Cadastro Filizola (posicional) |
| `../recextra.txt` | Receitas extras (opcional) |
| `../rec_ass.txt` | Receitas associadas (opcional) |

**Saídas:** `../itensSystel.txt`, `../receitasSystel.txt`, `../nutriSytel.txt`

---

### TXITENS-PARA-ITENS-E-CSV
Converte arquivos TXITENS para o formato SUITE NEO e para CSV.

**Entradas esperadas:**

| Arquivo | Descrição |
|---------|-----------|
| `../txitens.txt` | Itens TXITENS (posicional, mín. 71 chars/linha) |

**Saídas:** `Itens.txt`, `SYSTEL_CSV.csv`

---

## Como rodar

```bash
# Compilar
cd MGV-PARA-SYSTEL/MGV-PARA-SYSTEL
dotnet build

# Executar (monitora continuamente os arquivos de entrada)
dotnet run
```

## Requisitos

- .NET 6+ SDK
- Windows (caminhos `../` assumem a estrutura de pastas do sistema SYSTEL)
