# TECH IN Public Assets

Biblioteca pública de recursos gráficos utilizados pelos sistemas da **TECH IN SOLUÇÕES**.

Este repositório centraliza os assets utilizados em dashboards, documentação técnica, websites e demais aplicações da empresa.

---

## Objetivo

Disponibilizar uma biblioteca pública e versionada de imagens para utilização pelos sistemas oficiais da TECH IN, evitando duplicidade de arquivos e facilitando a manutenção dos recursos gráficos.

Os assets podem ser utilizados em:

- Grafana
- BookStack
- Websites
- Documentação Técnica
- Sistemas Web
- Aplicações Internas

---

## Estrutura

```text
techin-pub/
│
├── README.md
├── LICENSE
├── .gitignore
│
└── grafana
    ├── backgrounds/
    ├── banners/
    ├── fabricantes/
    ├── headers/
    ├── icons/
    ├── logos/
    └── wallpapers/
```

---

## Utilização

Os assets podem ser acessados diretamente através da CDN do jsDelivr.

### Produção (Recomendado)

```text
https://cdn.jsdelivr.net/gh/lucasnetotechin/techin-pub@v1.0/grafana/logos/logo-techin.png
```

### Desenvolvimento

```text
https://cdn.jsdelivr.net/gh/lucasnetotechin/techin-pub@main/grafana/logos/logo-techin.png
```

### GitHub Raw (Alternativo)

```text
https://raw.githubusercontent.com/lucasnetotechin/techin-pub/main/grafana/logos/logo-techin.png
```

---

## Versionamento

Este repositório utiliza **Versionamento Semântico (Semantic Versioning)** para publicação dos assets.

| Versão | Descrição                               |
| ------ | --------------------------------------- |
| `main` | Desenvolvimento contínuo                |
| `v1.0` | Primeira versão estável                 |
| `v1.1` | Novos assets sem mudanças incompatíveis |
| `v2.0` | Alterações significativas na estrutura  |

### Recomendação

- Utilize **`@main`** apenas durante desenvolvimento.
- Utilize sempre uma **tag (`@v1.x`)** em ambientes de produção.

Exemplo:

```text
https://cdn.jsdelivr.net/gh/lucasnetotechin/techin-pub@v1.0/grafana/icons/favicon.png
```

Dessa forma, alterações futuras não impactam dashboards já publicados.

---

## Organização dos Arquivos

Todos os arquivos devem seguir o padrão:

- letras minúsculas;
- sem espaços;
- separados por hífen (`-`);
- nomes descritivos.

Exemplos:

```text
logo-techin.png
logo-techin-purple.jpg
logo-techin-3d-dark.png
background-dark-blue.png
header-huawei.png
favicon.png
```

---

## Fluxo de Publicação

Após adicionar novos assets:

```bash
git add .
git commit -m "Adiciona novos assets"
git push
```

Quando a versão estiver validada:

```bash
git tag -a v1.1 -m "TECH IN Public Assets v1.1"
git push origin v1.1
```

A partir desse momento os novos assets poderão ser utilizados através da nova versão.

---

## Vantagens do jsDelivr

- CDN Global
- Cache automático
- Alta disponibilidade
- HTTPS nativo
- Baixa latência
- Integração direta com GitHub
- Não requer servidor próprio
- Gratuito

---

## Boas Práticas

- Organizar os arquivos por categoria.
- Evitar duplicidade de imagens.
- Utilizar PNG para logos com transparência.
- Utilizar JPG para backgrounds e wallpapers.
- Não alterar nomes de arquivos já publicados em versões estáveis.
- Criar uma nova versão sempre que novos assets forem disponibilizados.

---

## Licença

Este repositório contém recursos gráficos pertencentes à **TECH IN SOLUÇÕES**.

Os arquivos são disponibilizados publicamente para permitir sua utilização pelos sistemas oficiais da empresa.

A utilização destes assets por terceiros, fora dos sistemas oficiais da TECH IN, depende de autorização prévia por escrito.

Consulte o arquivo **LICENSE** para mais informações.

---

© 2026 TECH IN SOLUÇÕES. Todos os direitos reservados.
