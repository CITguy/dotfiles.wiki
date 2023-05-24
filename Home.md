# dotfiles
my dot files (integrates with [chezmoi][chezmoi-home] CLI util)

## Setting up a new machine

0. install homebrew
1. install chezmoi via homebrew

    ```sh
    brew install chezmoi
    ```

2. initialize from this repo 

    ```sh
    chezmoi init --apply git@github.com:CITguy/dotfiles.git
    ```
   
3. create local config (unique to machine)

    ```sh
    mkdir -p ~/.config/chezmoi
    touch ~/.config/chezmoi/chezmoi.toml
    ```
    
    1. define `data.email`
    
        ```toml
        [data]
          email = "user@domain"
        ```



[chezmoi-home]: https://www.chezmoi.io/