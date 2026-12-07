# Secretaria Paroquial

App estático em um único arquivo (`index.html`). Sem build, sem dependências, sem backend.

## Como publicar no Vercel via GitHub

### 1. Criar o repositório
1. No GitHub, clique em **New repository**
2. Nome sugerido: `secretaria-paroquial`
3. Deixe como **Public** (ou Private, o Vercel funciona nos dois)
4. **Não** marque "Add a README" — este projeto já tem um
5. Clique em **Create repository**

### 2. Enviar estes arquivos
Na pasta deste projeto, rode:

```bash
git init
git add .
git commit -m "Publica Secretaria Paroquial"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/secretaria-paroquial.git
git push -u origin main
```

> Ou, mais fácil: no GitHub, clique em **uploading an existing file** e arraste todos os arquivos desta pasta.

### 3. Conectar no Vercel
1. Acesse [vercel.com/new](https://vercel.com/new)
2. Clique em **Import** no repositório `secretaria-paroquial`
3. **Não mude nada**: Framework Preset = `Other`, Root Directory = `./`, Build Command vazio
4. Clique em **Deploy**

Pronto. O Vercel vai gerar um link como `https://secretaria-paroquial.vercel.app`.

## Como atualizar depois
Edite o `index.html`, faça commit e push — o Vercel publica sozinho a cada push na branch `main`.

## Dados
Os dados são salvos no navegador (localStorage) de cada aparelho. Use **Backup** dentro do app para exportar e **Restaurar** para importar em outro aparelho.
O código original tentava usar um banco `claude.use('db')` — fora daquele ambiente ele simplesmente cai para o modo local, sem quebrar nada.
