STOCK OFICINA — PWA V1.0.2 (caixas dinâmicas)

ALTERAÇÕES
- Inclui caixas A a O, sem omitir G e I.
- Inclui DISPLAYS, CI'S-A, CI'S-B, CI'S-C e TRANSISTORES-A.
- Lista de caixas carregada a partir do registo IndexedDB, permitindo acrescentar caixas sem alterar a lista fixa do código.
- O contador de caixas no painel inicial passa a ser dinâmico.
- Cache do service worker atualizada para V1.0.2.

IMPORTANTE
- Esta atualização não importa componentes nem apaga dados existentes.
- As antigas designações CX_TRANSISTORES_01, CX_TRANSISTORES_02 e CAIXA_CIRCUITOS_INTEGRADOS_02 não são criadas.
- Os dados permanecem locais no navegador/dispositivo. Faça sempre backup JSON antes de atualizar.

PUBLICAÇÃO
1. Faça uma cópia de segurança JSON da aplicação atual.
2. Extraia o conteúdo desta pasta para o repositório GitHub Pages, substituindo os ficheiros antigos.
3. Publique a atualização.
4. No Android, abra a aplicação com Internet e atualize/recarregue; se necessário feche e volte a abrir para renovar a cache.
5. Confirme no painel que aparecem 20 caixas.

Esta versão prepara a estrutura de caixas. A importação dos componentes será feita numa fase posterior, após validação do inventário mestre.


STOCK OFICINA V1.1 — FOTOGRAFIAS
- Adicionar fotografia na ficha do componente através do seletor de imagem/câmara do dispositivo.
- As imagens são redimensionadas para um máximo de 1400 px e convertidas para JPEG antes de guardar.
- As fotografias são guardadas no campo photo do componente (Data URL) na IndexedDB.
- A exportação JSON já inclui o campo photo; a importação restaura-o com o respetivo componente.
- Limite de ficheiro original: 20 MB; o ficheiro guardado é comprimido.
