# Развертывание

itmo_conspects использует GitHub Pages и GitLab CI для развертывания веб-страниц. За развертывание на GitLab отвечает конфиг [.gitlab-ci.yml](../.gitlab-ci.yml)

Чтобы ускорить развертывание сборка конспектов (компиляция Typst- и TeX-файлов в PDF с помощью [build.py](../build.py), сборка суперконспектов с помощью [superconspect.py](../superconspect.py)) производится локально, а получившиеся файлы (`*.pdf` и `*superconspect.md`) коммитятся вместе с исходниками. Также такой подход позволяет просматривать готовые PDF-файлы при клонировании репозитория

В качестве движка для преобразования Markdown-документов в HTML-страницы используется движок Jekyll и тема `jekyll-theme-primer`

## Локальное развертывание

Локальное развертывание полезно для тестирования JS-скриптов и визуального просмотра готовых страниц

Для локального развертывания потребуется:

1. Git, Make, GCC
2. Ruby версии 3.3

    * Для Windows:

        * Для установки Ruby можно воспользоваться RubyInstaller - <https://rubyinstaller.org/downloads/>. На странице нужно выбрать версию с Devkit, например, Ruby+Devkit 3.3.14-1. При выборе установки можно выбрать галочкой установку MSYS2, если его нет. При установке MSYS2 через RubyInstaller отдельно MSYS2 устанавливать не нужно и следующий пункт можно пропустить
        * Для установки Make и GCC можно воспользоваться дистрибутивом MSYS2 - <https://www.msys2.org/>
        * Для установки Git можно воспользоваться установщиком - <https://git-scm.com/install/windows>

    *   Для Linux можно воспользоваться менеджеров mise:

        ```bash
        curl https://mise.run | sh
        echo 'eval "$(~/.local/bin/mise activate bash)"' >> ~/.bashrc
        source ~/.bashrc
        ```

        Далее установить Ruby:

        ```
        mise use -g ruby@3.3
        ```        

        После этого нужно настроить `PATH`, чтобы пакеты Ruby устанавливались в домашнюю директорию без `sudo`:

        ```bash
        echo 'export GEM_HOME="$HOME/gems"' >> ~/.bashrc
        echo 'export PATH="$HOME/gems/bin:$PATH"' >> ~/.bashrc
        source ~/.bashrc
        ```

    *   В macOS можно воспользоваться пакетным менеджером [Homebrew](https://brew.sh/):

        ```bash
        brew install ruby@3.3
        ```

        Далее нужно настроить `PATH`:

        ```bash
        echo 'export PATH="/opt/homebrew/opt/ruby@3.3/bin:/opt/homebrew/lib/ruby/gems/3.3.0/bin:$PATH"' >> ~/.zshrc
        source ~/.zshrc
        ```

        Для систем на Intel нужно заменить `/opt/homebrew` на `/usr/local`

3.  Пакеты Bundler и Jekyll:

    ```bash
    gem install jekyll bundler
    ```

Далее нужно склонировать репозиторий:

```bash
git clone https://github.com/pelmesh619/itmo_conspects
cd itmo_conspects
```

Далее в корне репозитория нужно установить пакеты и запустить веб-сервер:

```bash
bundle install
bundle exec jekyll serve
```

Спустя некоторое время сайт будет доступен в браузере по адресу `localhost:4000/itmo_conspects`

