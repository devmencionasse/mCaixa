<div align="center">

# mCaixa

**Sistema de crates completo para servidores Paper 1.21+ — menus, chaves, loja e banco de dados.**

[![Paper](https://img.shields.io/badge/Paper-1.21+-blue?style=for-the-badge&logo=paper&logoColor=white)](https://papermc.io)
[![Java](https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=openjdk&logoColor=white)](https://adoptium.net)
[![Folia](https://img.shields.io/badge/Folia-suportado-brightgreen?style=for-the-badge)](https://papermc.io/software/folia)
[![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0-informational?style=for-the-badge)](https://github.com/SEU_USUARIO/AkkneCaixa/releases)

</div>

---

## Screenshots

<div align="center">

| Menu de recompensas | Loja de chaves |
|:---:|:---:|
| <img width="341" height="200" alt="{C62219D4-BD33-4F4B-A939-FBF3F86C8451}" src="https://github.com/user-attachments/assets/4a67df90-9192-44c1-b74e-0fb87e936298" />  |

| Lista de crates | Editor de recompensas |
|:---:|:---:|
| <img width="351" height="276" alt="{EC9A5FC5-31D3-490C-8A89-5271C7240CDF}" src="https://github.com/user-attachments/assets/922c925f-3bbd-4dc7-b80b-57f8d2e7bb1c" /> |

</div>

---

## Recursos

- **Crates por ID** — cada crate tem nome de exibição e até **21 recompensas** (7 por linha, menus de 4 a 6 linhas).
- **Crate física no mundo** — coloque o item da crate no chão para registrá-la; quebrar o bloco devolve o item.
- **Chaves por jogador** — contagem persistida no banco, consumida ao abrir a crate.
- **Loja de chaves por crate** — pacotes de **1, 3, 5, 10 e 25** chaves, preço configurável.
- **Três economias** — Vault, PlayerPoints ou OpenEco (com suporte a moeda por ID no OpenEco).
- **Dois bancos** — SQLite por padrão, MySQL opcional, com tradução automática de SQL entre os dois.
- **Placeholders** — `%scaixa_chaves_<id>%` via PlaceholderAPI.
- **Dois idiomas** — `pt-br` e `en`, trocáveis em um campo do `config.yml`.
- **Folia** — agendamento por entidade (`player.getScheduler()`), sem tasks globais.
- **Tudo por menu** — criar, editar, deletar, abrir e dar chaves sem editar arquivo à mão.

---

## Instalação

1. Baixe o `AkkneCaixa-1.0.jar` em [Releases](../../releases).
2. Coloque em `plugins/` do servidor.
3. Inicie o servidor uma vez para gerar `plugins/AkkneCaixa/`.
4. Ajuste `config.yml` (idioma, banco, lojas) e rode `/caixa reload`.
5. Opcional: instale **Vault**, **PlayerPoints**, **OpenEco** e **PlaceholderAPI** para as integrações.

Requer **Java 21** e **Paper 1.21 ou superior**.

---

## Comandos

### `/caixa` — administração

Permissão: `scaixa.admin`

| Comando | O que faz |
|---|---|
| `/caixa criar <id> [nome]` | Cria uma crate e abre o editor |
| `/caixa editar [id]` | Abre o editor de recompensas |
| `/caixa abrir <id> [jogador]` | Abre o menu de recompensas para um jogador |
| `/caixa give <id> <qtd> [jogador\|all]` | Entrega chaves (alias: `/caixa dar`) |
| `/caixa setar <id>` | Define o bloco mirado como crate |
| `/caixa reload` | Recarrega configuração, lojas e caches |

### `/crate <id>`

Abre o menu de uma crate. Permissão: `scaixa.admin`.

---

## Permissões

| Permissão | Descrição | Padrão |
|---|---|---|
| `mcaixa.admin` | Acesso total ao sistema de crates | `op` |

---

## Placeholders

| Placeholder | Retorno |
|---|---|
| `%mcaixa_chaves_<id>%` | Quantidade de chaves do jogador na crate `<id>` |
| `%mcaixa_chaves_<id>%` com crate inexistente | `0` |
| Jogador offline / inválido | `0` |

Exemplo em holograma ou scoreboard:

```text
Chaves VIP: %scaixa_chaves_vip%
```

---

## Configuração

```yaml
language: "pt-br"          # pt-br | en

database:
  mysql:
    enabled: false         
    host: localhost
    port: 3306
    database: scaixa
    username: root
    password: ""

caixas:
  vip:
    shop:
      enabled: true
      economy: vault       # vault | player_points | open_eco
      price: 100.0         # preço por chave; pacotes 1/3/5/10/25 multiplicam
      currency-id: ""      # apenas open_eco (ex: gems); vazio = moeda padrão
```

A seção `caixas.<id>.shop` é criada automaticamente quando você cria a crate. `enabled: true` mais `price` maior que zero ativa a loja; sem isso o menu mostra apenas a contagem de chaves.

Textos de interface ficam em `plugins/mCaixa/language/pt-br.yml` e `en.yml` — títulos de menu, lore, mensagens de sucesso, erro e comando.

---

## Banco de dados

| Tabela | Conteúdo |
|---|---|
| `caixas` | `id`, `display_name`, `items` (recompensas em Base64) |
| `player_keys` | `uuid`, `caixa_id`, `amount` |
| `crate_locations` | `world`, `x`, `y`, `z`, `caixa_id` |

O mesmo schema roda nos dois bancos. Com MySQL ativo, o plugin converte o SQL na hora (`TEXT` → `VARCHAR(191)`, `ON CONFLICT` → `ON DUPLICATE KEY UPDATE`, `INSERT OR IGNORE` → `INSERT IGNORE`).

O driver MySQL é reempacotado no jar sob `com.mencionasse.caixa.libs.mysql` pelo `maven-shade-plugin`, então o servidor não precisa da lib instalada.

---


## Créditos

Plugin original **mCaixa**, criado por **Mencionasse**.

Este repositório mantém o código-fonte decompilado do plugin, reorganizado como projeto Maven pronto para build. Diretório de dependências embutidas (MySQL Connector/J, protobuf) não faz parte do código do plugin e não é versionado aqui.

<div align="center">

<sub>Feito para Paper 1.21+ · Java 21</sub>

</div>
