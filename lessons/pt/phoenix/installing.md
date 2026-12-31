%{
  version: "1.1.0",
  title: "Instalando o Phoenix",
  excerpt: """
  Com alguns passos simples, você pode instalar e criar seu primeiro projeto Phoenix.
  """
}
---

## Primeiros passos

### Algumas considerações

Antes de criar um projeto Phoenix, precisaremos instalar o Elixir. A versão mais recente do framework Phoenix requer o [Elixir 1.15 ou posterior](https://hexdocs.pm/phoenix/installation.html#elixir-1-15-or-later) e o [Erlang 24 ou posterior](https://hexdocs.pm/phoenix/installation.html#erlang-24-or-later).

Também precisaremos de algum banco de dados para executar nossa aplicação; recomendamos instalar o PostgreSQL. Você pode consultar os [guias de instalação](https://wiki.postgresql.org/wiki/Detailed_installation_guides) para instalá-lo.

**Usuários de Linux**: talvez precisemos instalar o [inotify-tools](https://github.com/inotify-tools/inotify-tools/wiki) para executar a aplicação Phoenix.

### Instalando o Phoenix

Para começar, precisamos instalar o gerenciador de pacotes Hex. O gerenciador de pacotes é necessário para obter a aplicação Phoenix, porque algumas dependências são instaladas com ele, e algumas dependências extras podem ser necessárias ao longo do caminho.

```bash
mix local.hex
```

Depois de instalar o gerenciador de pacotes Hex, podemos instalar o gerador `phx.new`.

```bash
mix archive.install hex phx_new
```

Teremos todas as ferramentas necessárias para criar um projeto Phoenix.

Observação: precisaremos responder `Y` para permitir a instalação de ambos.

## Criando o primeiro projeto Phoenix

Para criar um novo projeto, basta executar o comando `mix phx.new` a partir de qualquer diretório para inicializar nossa aplicação Phoenix. No exemplo abaixo, estamos criando um novo projeto com o nome `hello`.

```bash
$ mix phx.new hello
* creating hello/config/config.exs
* creating hello/config/dev.exs
* creating hello/config/prod.exs
...
Fetch and install dependencies? [Yn]
```

Depois que a instalação terminar, podemos acessar a pasta do projeto com `cd hello`.

### Configuração do banco de dados

Precisamos configurar nosso projeto para se conectar ao nosso banco de dados local. Vá até a pasta `config/` e abra o arquivo `dev.exs`, e veremos um arquivo parecido com este.

Não se esqueça de alterar as configurações de nome de usuário e senha (se necessário). Também pode ser necessário alterar o ambiente de testes (`config/test.exs`).

```elixir
# Configure your database
config :hello, Hello.Repo,
  username: "postgres", # Altere o nome de usuário do seu banco de dados
  password: "postgres", # Altere a senha do seu banco de dados
  database: "hello_dev",
  hostname: "localhost",
  show_sensitive_data_on_connection_error: true,
  pool_size: 10
...
...
```

Agora podemos criar o banco de dados da aplicação com:

```bash
mix ecto.create
```

### Executando a aplicação

Por fim, podemos executar a aplicação com:

```bash
mix phx.server
```

Por padrão, as aplicações Phoenix são executadas na porta 4000. Se formos para <http://localhost:4000>, deveremos ver esta página:

![Página Hello Phoenix](/images/hello_phoenix.png)
