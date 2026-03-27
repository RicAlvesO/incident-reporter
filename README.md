# Incident Reporter

Sistema em Python para geração automática de relatórios formais e apresentações executivas a partir de dados de um incidente de cibersegurança.

O relatório e a apresentação partilham agora o mesmo sistema de branding e styling:

- paleta corporativa comum inspirada nos repositórios de referência analisados
- tipografia e hierarquia visual consistentes entre documento e slides
- suporte bilingue com uma única variável de linguagem (`pt` ou `en`)
- branding estável e dados institucionais em `config/branding.json`

## Saídas

Para cada incidente, o script produz **dois PDFs**:

| Ficheiro | Descrição |
|---|---|
| `output/report_<titulo>.pdf` | Relatório detalhado (LaTeX `article`) |
| `output/slides_<titulo>.pdf` | Apresentação Beamer (16:9) |

---

## Pré-requisitos

### Python

- Python 3.10 ou superior
- Biblioteca **Jinja2** (ver instalação abaixo)

### LaTeX

É necessária uma distribuição TeX com `pdflatex`. São suportadas:

| Sistema | Distribuição recomendada | Instalação |
|---|---|---|
| Ubuntu / Debian | TeX Live | `sudo apt install texlive-full` |
| Fedora / RHEL | TeX Live | `sudo dnf install texlive-scheme-full` |
| macOS | MacTeX | `brew install --cask mactex` |
| Windows | MiKTeX | [miktex.org](https://miktex.org) |

> **Nota:** O script continua a funcionar mesmo sem LaTeX instalado — nesse caso gera os ficheiros `.tex` mas não os compila para PDF. Pode compilar manualmente depois:
> ```bash
> pdflatex -output-directory output/ output/report_<titulo>.tex
> pdflatex -output-directory output/ output/report_<titulo>.tex  # 2ª passagem para índice
> ```

---

## Instalação

```bash
# 1. Clone ou descarregue o repositório
cd incident-reporter

# 2. (Opcional) Crie um ambiente virtual
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# 3. Instale as dependências Python
pip install -r requirements.txt
```

---

## Utilização

### Modo Interativo

```bash
python generate_report.py
python generate_report.py --lang en
```

O script irá solicitar cada campo do incidente de forma guiada. Os campos com `[valor predefinido]` aceitam Enter para usar o valor sugerido.

**Campos recolhidos:**

| Categoria | Campos |
|---|---|
| Informação Geral | Título, data, tipo, severidade, origem, utilizadores afetados, duração, distribuição geográfica, impacto económico |
| Análise | Resumo, sistemas afetados, deteção, vulnerabilidades, análise do ataque, causa raiz, efeitos |
| Timeline | Lista de eventos com data/hora e descrição |
| Medidas | Ações imediatas, ações pós-incidente |
| Conclusão | Conclusão, lições aprendidas |
| Referências | Lista de referências, informação sobre anexos |

### Modo Demo

Usa um incidente de exemplo pré-preenchido (ataque de phishing):

```bash
python generate_report.py --demo
python generate_report.py --demo --lang en
```

Os PDFs são gerados em `output/` sem necessidade de introduzir qualquer dado.

### Seletor de Idioma

Pode alternar o idioma de ambos os artefactos com `--lang`:

```bash
python generate_report.py --lang pt
python generate_report.py --lang en
```

Valores suportados:

- `pt` - relatório e apresentação em português
- `en` - relatório e apresentação em inglês

---

## Estrutura do Repositório

```
incident-reporter/
├── config/
│   └── branding.json          # branding e dados institucionais estaveis
├── templates/
│   ├── report_template.tex     # Template do relatório detalhado (article)
│   └── slides_template.tex     # Template da apresentação (Beamer)
├── output/                     # PDFs e .tex gerados (criado automaticamente)
├── generate_report.py          # Script principal
├── requirements.txt
└── README.md
```

---

## Templates LaTeX

Os templates usam delimitadores personalizados para evitar conflitos com a sintaxe LaTeX:

| Elemento | Sintaxe |
|---|---|
| Variável | `<<< nome_da_variavel >>>` |
| Bloco (for / if) | `<@ for item in lista @>` … `<@ endfor @>` |
| Comentário | `<# Este texto é ignorado #>` |

### Personalização

Para adaptar os templates ao estilo da sua organização, edite os ficheiros em `templates/`:

- **Branding:** Modifique as cores e dados institucionais em `config/branding.json`
- **Textos fixos:** Ajuste o dicionário `LANGUAGE_PACKS` em `generate_report.py`
- **Tema Beamer:** Substitua `\usetheme{Madrid}` por outro tema no `slides_template.tex`
- **Campos adicionais:** Adicione novos placeholders `<<< campo >>>` aos templates e o campo correspondente em `generate_report.py`

### Configuração de Branding

O ficheiro `config/branding.json` concentra valores que tendem a mudar pouco:

- cores da marca
- nome da organização
- nome do departamento
- nome da equipa de segurança
- email de contacto

Exemplo:

```json
{
	"brand": {
		"primary": "058DC7",
		"alert": "ED561B"
	},
	"company": {
		"department": {
			"pt": "Departamento de Ciberseguranca",
			"en": "Cybersecurity Department"
		},
		"contact_email": "soc@organizacao.pt"
	}
}
```

---

## Variáveis Disponíveis nos Templates

| Variável | Tipo | Descrição |
|---|---|---|
| `incident_title` | string | Título do incidente |
| `incident_date` | string | Data de deteção |
| `incident_type` | string | Tipo de incidente |
| `severity` | string | Nível de severidade |
| `incident_origin` | string | Origem (Externa/Interna) |
| `affected_users` | string | Utilizadores afetados |
| `incident_duration` | string | Duração do incidente |
| `geographic_distribution` | string | Distribuição geográfica |
| `economic_impact` | string | Impacto económico |
| `incident_summary` | string | Descrição detalhada (parágrafos) |
| `incident_summary_short` | string | Descrição resumida (1 linha) |
| `incident_effects` | string | Efeitos principais |
| `root_cause` | string | Causa raiz |
| `affected_systems` | string | Sistemas afetados |
| `detection_description` | string | Como foi detetado |
| `vulnerabilities` | string | Vulnerabilidades exploradas |
| `attack_analysis` | string | TTPs e análise do ataque |
| `timeline_events` | list `[{time, description}]` | Eventos cronológicos |
| `immediate_actions` | string | Ações de resposta imediata |
| `post_incident_actions` | string | Ações pós-incidente |
| `conclusion` | string | Conclusão |
| `lessons_learned` | string | Lições aprendidas |
| `references` | list `[string]` | Lista de referências |
| `annexes` | string | Informação sobre anexos |
| `generation_date` | string | Data de geração (automático) |
| `language` | string | Idioma selecionado (`pt` ou `en`) |
| `labels` | object | Textos localizados usados pelos templates |
| `brand` | object | Tokens de branding partilhados pelos templates |
| `company` | object | Dados institucionais carregados de `config/branding.json` |

---

## Notas de Segurança

- Os relatórios gerados contêm informação sensível. Trate os PDFs como **CONFIDENCIAIS**.
- Não armazene dados de incidentes reais no repositório Git.
- Adicione `output/` ao `.gitignore` para evitar publicação acidental de relatórios.

---

## Dependências

Ver [requirements.txt](requirements.txt).
