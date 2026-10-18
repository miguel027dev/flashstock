# Flash Stock — Site + Painel de Móveis Planejados

Aplicação Flask com catálogo público de móveis planejados e painel administrativo para gerenciamento de produtos e imagens.

## Funcionalidades

- Landing page, página institucional e catálogo com filtros.
- Páginas individuais de produtos, com galeria de fotos e especificações.
- Painel autenticado para cadastrar, editar e remover produtos.
- Gestão de categorias, medidas, materiais, acabamentos, preços estimados e visibilidade.
- Persistência em SQLite.

## Executar localmente

```bash
pip install -r requirements.txt
python app.py
```

Acesse `http://localhost:5000`.

## Acesso administrativo

O acesso à área `/login` deve ser configurado em ambiente seguro. **Não publique credenciais reais no README ou no código-fonte.** Caso tenha usado credenciais de teste compartilhadas, substitua-as antes de colocar o projeto em produção.

## Estrutura

```text
app.py
templates/
static/
  css/
  js/
  uploads/
  assets/
```

O banco `flashstock.db` é criado automaticamente na primeira execução.
