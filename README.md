# Site Garcia Leão Odontologia

Site estático, sem etapa de build e sem dependências.

## Arquivos

- `index.html`: página completa (textos, estilos e scripts)
- `404.html`: página de endereço não encontrado
- `img/`: fotos
- `fonts/`: Libertinus Serif e Figtree (licença SIL OFL)
- `favicon.svg`: ícone da aba
- `vercel.json`: cabeçalhos de segurança e cache
- `robots.txt`: libera a indexação

## 1. Enviar ao GitHub

Pelo site: crie um repositório vazio, clique em "uploading an existing file" e arraste **o conteúdo** desta pasta. O `index.html` precisa ficar na raiz do repositório.

Pelo terminal, dentro desta pasta:

```bash
git init
git add .
git commit -m "Site Garcia Leão Odontologia"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/garcia-leao-site.git
git push -u origin main
```

## 2. Publicar na Vercel

1. Add New > Project e importe o repositório.
2. Framework Preset: **Other**.
3. Build Command e Output Directory: deixe em branco. Root Directory: `./`.
4. Deploy.

Cada novo envio para a branch `main` atualiza o site.

## 3. Domínio

Em Settings > Domains, adicione o domínio e copie para o Registro.br os registros DNS que a Vercel mostrar.

## Antes de divulgar

- [ ] CRO do Dr. Olímpio (procure "CRO-MG a confirmar" no `index.html`)
- [ ] Responsável técnico e CRO da clínica (procure "a confirmar" no rodapé)
- [ ] Autorização de uso de imagem dos três dentistas
- [ ] WhatsApp da recepção conferido (procure `5531973412870`)
- [ ] WhatsApp de urgência do Dr. Guilherme conferido (procure `5531992213776`)
- [ ] Fotos originais em alta resolução, com os mesmos nomes de arquivo em `img/`
