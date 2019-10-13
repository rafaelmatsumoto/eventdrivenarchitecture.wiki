# [Requisitos Google Cloud](https://github.com/rafaelmatsumoto/eventdrivenarchitecture/wiki/Google-Cloud)

# Instalando Ruby

* Archlinux:

* Instalando rbenv (Ruby Version Manager):

```sh
yay rbenv
```
* Instalando ruby (latest):

```sh
rbenv install 2.6.3
```

```sh
rbenv global 2.6.3
```
* Verificando versão:

```sh
ruby -v
```
* Instalando bundle (gerenciador de dependências):

```sh
gem install bundler
```

```sh
rbenv rehash
```

# Documentação

* [Ruby](https://ruby-doc.com/docs/ProgrammingRuby/)

# Mailcatcher

* SMTP utilizado para enviar e-mails

* [Mailcatcher Repo](https://github.com/sj26/mailcatcher)

```sh
gem install mailcatcher
```
```sh
mailcatcher
```
_Observação: Não colocar a gem mailcatcher no Gemfile por questões de conflito_

E-Book Grátis:

https://www.confluent.io/thank-you/designing-event-driven-systems/
