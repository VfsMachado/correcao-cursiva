# Correção de Cursiva

Planilha simples para acompanhar a correção dos cadernos de cursiva: nome de cada aluno e duas colunas de correção (🟢 Ótimo · 🟡 Bom · 🔴 Melhorar).

## Como usar

- **+ Adicionar** / **Colar lista de nomes**: cadastra alunos (a lista fica em ordem alfabética).
- Toque na célula da correção para marcar o resultado.
- **↻ Refez? / ↻ Rever**: quando o aluno refaz o caderno depois de uma correção, toque no botão embaixo da nota. A linha fica destacada até a revisão. Trocar a nota tira a marcação, ou toque de novo no botão.
- **Refizeram · para rever**: mostra quantos alunos esperam revisão. Toque para ver só esses alunos.
- **Baixar Excel**: planilha .xlsx formatada (cores por nota, cabeçalho fixo, filtro e resumo com totais). Cada saída é identificada pela data e pelo número da saída no dia, no nome do arquivo (`correcao-cursiva_2026-11-30_saida-02.xlsx`) e no topo da planilha. Correções a rever aparecem como "Ótimo · REVER", em lilás.
- **Copiar p/ Google Planilhas**: copia a tabela com as cores. No Google Planilhas, abra uma planilha em branco, clique em A1 e cole (Ctrl+V). Conta como uma saída numerada, igual ao Excel.
- **Google Planilhas com o arquivo**: o .xlsx também abre direto no Google Planilhas (Arquivo → Importar → Upload, ou abrindo o arquivo pelo Google Drive), com cores, filtro e o resumo calculando.
- **Baixar CSV**: salva uma cópia simples (é o formato aceito pelo **Importar CSV**), com as colunas "Rever 1" e "Rever 2".
- **Importar CSV**: carrega um CSV no mesmo formato. Alunos que já existem são atualizados, e os novos são adicionados.

## Onde ficam os dados

Tudo fica salvo **no navegador do aparelho** (localStorage). Não vai para nenhum servidor.
Por isso:

- Use sempre o **mesmo aparelho e o mesmo navegador**.
- Limpar os dados do navegador apaga a planilha. Baixe o CSV de vez em quando como backup.
- Para passar para outro aparelho: **Baixar CSV** num e **Importar CSV** no outro.

## Publicação

Site estático (um único `index.html`), publicado pelo GitHub Pages a partir da branch `main`, pasta raiz.
