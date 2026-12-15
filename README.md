# linktree-nicolabragafoto

Linktree do @nicolabragafoto com os álbuns da Fotopix em destaque — publicado em **linktree.nicolabraga.app** (Vercel).

## Estrutura

```
index.html                       → a página inteira (layout, estilos e script)
data/albums.json                 → álbuns recentes (gerado automaticamente)
assets/                          → foto de perfil, logo, ícones e imagem de compartilhamento
scripts/sync-fotopix.mjs         → busca os álbuns na Fotopix e regrava data/albums.json
.github/workflows/sync-fotopix.yml → roda o sync nos horários de treino
vercel.json                      → cache dos dados e das imagens
```

## Como a página funciona

- **Evento em destaque:** a próxima prova cadastrada na Fotopix (álbum cujo título não começa com "Treino" e com data de hoje em diante). Se não houver prova futura na lista, mostra a última prova.
- **Saiu hoje:** os álbuns do dia mais recente, com a cor do dia da semana dos stories.
- **Álbuns recentes:** lista com filtros — Beira Mar Manhã, Tarde|Noite, Sabiaguaba, Eusébio (Jardins de Monet e Cidade Alpha), Iguatemi e Provas.
- Links fixos: WhatsApp (grupo), orçamento (WhatsApp direto), portfólio (nickolabraga.com.br), Instagram, Fotopix e Fotto. Para trocar, edite os `<a class="link">` em `index.html`.

## Atualização automática

O workflow `sync-fotopix.yml` roda `node scripts/sync-fotopix.mjs nicolabragafoto` de 20 em 20 minutos nas faixas 07h–10h e 17h–20h (Fortaleza). Se houver álbum novo, ele commita `data/albums.json` e a Vercel publica sozinha.

Cada álbum em `data/albums.json` tem: `id`, `title`, `date` (dd/mm/aaaa), `iso` (aaaa-mm-dd), `url`, `local`, `capa`.

Para rodar na mão: GitHub → **Actions → Sync álbuns fotopix → Run workflow**.
