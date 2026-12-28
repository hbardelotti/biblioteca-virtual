# 📚 Biblioteca Virtual

![C#](https://img.shields.io/badge/C%23-.NET%20Framework%204.8-purple) ![MySQL](https://img.shields.io/badge/MySQL-banco%20de%20dados-blue) ![Windows Forms](https://img.shields.io/badge/UI-Windows%20Forms-lightgrey)

Aplicação desktop em **C# (Windows Forms)** para gerenciar o acervo de uma biblioteca: cadastro de livros com autor, gêneros, editora e capa, navegação pelo acervo e controle de disponibilidade. Os dados ficam em um banco **MySQL**.

Projeto em grupo da disciplina de **Programação Orientada a Objetos** — Análise e Desenvolvimento de Sistemas, Fatec Taquaritinga.

## Funcionalidades

- Cadastro de livros com título, ano de publicação, editora, imagem da capa, autor e um ou mais gêneros
- Tela de consulta com navegação pelo acervo (anterior / próximo), exibindo capa e dados do livro
- Controle de disponibilidade (disponível / emprestado), com indicador visual
- Criação automática do banco e das tabelas na primeira execução

## Conceitos aplicados

- **Orientação a Objetos:** classes de domínio `Livro`, `Autor` e `Genero`, com relacionamentos entre elas
- **Padrão Repository:** a classe `LivroRepositorio` concentra todo o acesso ao banco, separando a interface das regras de persistência
- **Banco relacional:** tabelas `livro`, `autor`, `genero` e a tabela associativa `livro_genero` (relação N:N), com chaves estrangeiras
- **Consultas parametrizadas** (`@parametro`) para evitar SQL Injection

## Estrutura

```
Biblioteca.sln
Biblioteca/
  Livro.cs, Autor.cs, Genero.cs   classes de domínio
  LivroRepositorio.cs             acesso ao MySQL (padrão Repository)
  Form1.cs / Form1.Designer.cs    interface Windows Forms
  Program.cs                      ponto de entrada
  Sources/Images/                 ícones de disponível / indisponível
```

## Como rodar

Requisitos: **Windows**, **Visual Studio** (com .NET Framework 4.8) e **MySQL** rodando localmente (por exemplo, via XAMPP).

1. Abra `Biblioteca.sln` no Visual Studio.
2. Restaure os pacotes NuGet (o Visual Studio faz isso ao compilar; o principal é o `MySql.Data`).
3. Confira a conexão em `Biblioteca/LivroRepositorio.cs` — o padrão é `Server=localhost; Uid=root; Pwd=` (usuário root sem senha, configuração padrão do XAMPP). Ajuste se o seu MySQL usar outra senha.
4. Execute (F5). O banco `Biblioteca` e as tabelas são criados automaticamente.

## Equipe

Henrique Bardelotti · Fabricio Rodrigues · Gabriel Esquetini · Leonardo Beraldo

---

Publicado por **Henrique Ribeiro Bardelotti** — [LinkedIn](https://linkedin.com/in/henrique-r-2b9874138)
