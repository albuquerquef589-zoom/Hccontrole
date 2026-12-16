# HC — Headcount por área

Dashboard e base de funcionários por área (COND 3, 4, 5, 6, MWO, WRAC, EVAP 1, 2 e 4).

- **Tela inicial:** total de HC, total por categoria e um botão para cada área.
- **Ao clicar na área:** abre a base daquela área, com filtro por categoria (Assistente, Conferente, Abastecedor, Terceiros), busca, e botões para adicionar, editar e excluir.
- **Zonas (COND e EVAP):** cada pessoa pode ser ligada a uma zona (Zona A, B, C, Zona de abastecimento ou Área de Picking), que indica para onde o abastecedor alimenta, com filtro próprio.
- **Exportar/Importar CSV:** abre direto no Excel. Colunas: Matrícula;Nome;Categoria;Turno;Status;Área;Zona.
- **`HC_Headcount.xlsx`:** versão em Excel do mesmo projeto, com dashboard e uma aba por área.

## Como publicar no GitHub Pages

1. Crie um repositório novo (ex.: `hc`).
2. Envie `index.html`, `README.md` e `HC_Headcount.xlsx` (Add file → Upload files).
3. Em **Settings → Pages**, escolha *Deploy from a branch*, branch `main`, pasta `/ (root)`.
4. O site fica em `https://SEU-USUARIO.github.io/hc/`.

## Observação sobre os dados

Os dados ficam salvos no navegador de quem usa (localStorage), então cada aparelho tem a sua cópia. Para levar os dados de um aparelho para outro, use Exportar/Importar CSV. Não coloque dados pessoais sensíveis em um repositório público.

## Personalizar

No início do `<script>` do `index.html` estão as listas `AREAS`, `CATS` e `STATUS`.
