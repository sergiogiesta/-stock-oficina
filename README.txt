# STOCK OFICINA — PWA inicial

## Conteúdo
- index.html, styles.css, app.js: aplicação.
- manifest.webmanifest: configuração instalável.
- sw.js: cache offline.

## Instalação / teste
1. Coloque os ficheiros num alojamento HTTPS (por exemplo, GitHub Pages ou outro alojamento estático).
2. Abra o endereço no Chrome do Android.
3. Escolha «Instalar aplicação» ou «Adicionar ao ecrã principal».
4. Abra a aplicação uma vez com Internet; depois os ficheiros principais ficam em cache para utilização offline.

Também pode testar num computador com servidor local. Service workers e instalação PWA exigem HTTPS ou localhost.

## Dados
Os dados são guardados no IndexedDB do navegador/dispositivo. Utilize regularmente «Backup > Exportar JSON».
A importação JSON aceita ficheiros exportados por esta aplicação. A opção «Substituir tudo» apaga os dados locais antes da importação.

## Limitações desta primeira versão
- As caixas A, B, C, D, E, F, H, J, K, L, M, N e O são pré-criadas, mas os componentes não são inventados nem pré-carregados.
- A posição é texto livre; a aplicação avisa se a mesma posição da mesma caixa já estiver associada a outro componente.
- As fotografias são guardadas como dados locais; imagens grandes ocupam espaço.
- A sincronização entre dispositivos, leitura de códigos QR/barras, histórico detalhado e edição de configuração de compartimentos ficam para fases seguintes.
- Não limpe os dados do Chrome sem exportar uma cópia de segurança.

## Importante
Esta é uma versão inicial funcional para testes, não uma versão final validada. Teste com alguns registos fictícios antes de importar ou introduzir todo o inventário real.
