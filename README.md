# Terceirão Ibituruna 2027 · Hub

Site de apresentação da Hub Formaturas para o Terceirão Ibituruna 2027 (Governador Valadares), com portfólio em vídeo e formulário "Monte o baile".

## Conteúdo da pasta

- `index.html`: o site inteiro (página, estilos e scripts)
- `img/`: foto da equipe e capas dos vídeos
- `tiradentes_web.mp4`, `univale9_web.mp4`, `ufjf17_web.mp4`: vídeos dos bailes (todos abaixo de 35 MB)
- `thumb.jpg`: imagem de prévia quando o link é compartilhado

## Publicar no GitHub Pages

1. Crie um repositório novo no GitHub (ex.: `terceirao-ibituruna-2027`).
2. Envie **todos os arquivos desta pasta** para a raiz do repositório (Add file → Upload files). Mantenha a pasta `img` com esse nome.
3. Vá em **Settings → Pages**, em *Build and deployment* escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Em 1 a 2 minutos o site fica no ar em `https://SEU-USUARIO.github.io/terceirao-ibituruna-2027/`.

## Envio do formulário (FormSubmit)

O botão **Enviar relatório** manda as respostas pelo FormSubmit para `andre.rodrigues@somosahub.com.br`, com cópia para `joao.freitas@somosahub.com.br`.

**Ativação obrigatória (só uma vez):**

1. Com o site no ar, faça um envio de teste pelo próprio formulário.
2. O FormSubmit manda um e-mail de ativação para **andre.rodrigues@somosahub.com.br** (confira também o spam).
3. O André clica em **Activate Form**. A partir daí, todo envio chega por e-mail para os dois.

Enquanto o formulário não for ativado, os envios **não** chegam. Por isso, faça o teste e a ativação antes de mandar o link para a turma.

**Opcional, depois da ativação:** o FormSubmit envia ao André um endereço aleatório (ex.: `https://formsubmit.co/ajax/abc123...`). Para não deixar o e-mail dele visível no código, troque a linha abaixo no `index.html` por esse endereço:

```js
const FORM_URL='https://formsubmit.co/ajax/andre.rodrigues@somosahub.com.br';
```

## Outros contatos do site

- WhatsApp do André: https://wa.me/5531997776749
- Instagram: https://www.instagram.com/somosahub/
