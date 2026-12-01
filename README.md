# Correção de Cursiva

Planilha simples para acompanhar a correção dos cadernos de cursiva: nome de cada aluno e duas colunas de correção (🟢 Ótimo · 🟡 Bom · 🔴 Melhorar).

## Como usar

- **+ Adicionar** / **Colar lista de nomes**: cadastra alunos (a lista fica em ordem alfabética).
- Toque na célula da correção para marcar o resultado.
- **Baixar Excel**: planilha .xlsx formatada (cores por nota, cabeçalho fixo, filtro e resumo com totais).
- **Baixar CSV**: salva uma cópia simples (é o formato aceito pelo **Importar CSV**).
- **Importar CSV**: carrega um CSV no mesmo formato. Alunos que já existem são atualizados, e os novos são adicionados.

## Onde ficam os dados

Tudo fica salvo **no navegador do aparelho** (localStorage). Não vai para nenhum servidor.
Por isso:

- Use sempre o **mesmo aparelho e o mesmo navegador**.
- Limpar os dados do navegador apaga a planilha. Baixe o CSV de vez em quando como backup.
- Para passar para outro aparelho: **Baixar CSV** num e **Importar CSV** no outro.

## Publicação

Site estático (um único `index.html`), publicado pelo GitHub Pages a partir da branch `main`, pasta raiz.
