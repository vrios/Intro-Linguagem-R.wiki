# Instalação dos Softwares
No nosso curso usaremos o *R* e o *RStudio* para editar os códigos e realizar as análises, e o Git para controlar as versões dos códigos. O Git não é necessário para se usar o R, então sua instalação é opcional, mas fortemente recomendada, principalmente para as aulas finais do curso.

## Instalando R
O *R* possui uma distribuição base que tem uma interface básica chamada RGui (exceto em Linux), que vem com toda a funcionalidade necessária para se usar o programa.
1. vá em [CRAN](https://cran.r-project.org/mirrors.html) e escolha um site próximo a você ([NBCGIB](http://nbcgib.uesc.br/mirrors/cran/) fica em Santa Cruz, BA).
1. Escolha seu sistema operacional e siga as instruções (cada sistema instala de um jeito diferente).
1. Na instalação, escolha aceitar as configurações padrão. Se você usa Mac, talvez tenha que instalar o XCode, veja na App Store a versão adequada para seu sistema
1. Pronto.

## Instalando o RStudio
O RStudio é uma interface gráfica que traz uma série de facilidades e melhoramentos na usabilidade do R, extendendo as capacidades da interface básica. Em nossas aulas, iremos usar o RStudio ao invés da interface básica. Para usar o RStudio, é necessário ter o R instalado.
1. Vá em [RStudio](https://www.rstudio.com/products/rstudio/download/) e escolha seu sistema operacional.
2. Instale e escolha as configurações padrão.
3. Pronto.

## Instalando o Git (opcional)
O Git está disponível com instruções de instalação em  [Git](https://git-scm.com/book/pt-br/v1/Primeiros-passos-Instalando-Git).

### Se você usa Linux
Provavelmente já tem uma versão do Git instalado, senão escolha uma opção abaixo.
1. Se você usa um Linux derivado do Debian, como Ubuntu ou Mint, abra um terminal e digite `apt-get install git`.
2. Se você usa um Linux derivado do Fedora, digite `yum install git-core`.
3. Se você não sabe de qual distribuição seu Linux é derivado, muito provavelmente é uma versão do Debian/Ubuntu.

### Se você usa Mac:
1. Baixe o instalador em [Git OSX](http://sourceforge.net/projects/git-osx-installer/), ou, por linha de comando, se você tiver MacPorts instalado, digite `sudo port install git-core +svn +doc +bash_completion +gitweb`

### Se você usa Windows:
1. Baixe o instalador em [Git for Windows](https://git-for-windows.github.io/) .
2. Execute o instalador e siga as instruções, aceitando as opções padrão.

## Configurando o Git  
Para usar o Git, você precisa criar um nome de usuário e um email que serão usados para identificar todas suas ações. Para isso, abra uma janela de terminal, ou a janela do Git for Windows (veja em Programas -> Git -> Gith Bash , e digite as linhas abaixo, substituindo `myName` pelo seu nome de usuário e `MyEmail` pelo seu endereço de email. Seu nome tem de vir entre aspas.

1. `git config --global user.name "myName"`
2. `git config --global user.email myEmail`

Nós usaremos o Git por dentro do RStudio, então não precisamos nos preocupar com outras configurações por enquanto.

### Criando uma conta do GitHub
Uma das grandes utilidades do Git é a possibilidade de usar um repositório online para seus códigos, resumidamente, um site de backup externo que pode ou não ser de acesso público. Existem vários repositórios online e gratuitos, os principais sendo [Github](https://github.com/), [Bitbucket](https://bitbucket.com) e [GitLab](https://gitlab.com). Na aula, iremos falar mais sobre eles, mas por enquanto, recomendo criar uma conta do [GitHub](https://github.com/).