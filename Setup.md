# assuming you have a user setup

doas apk add fish
echo "fish" >> ~/.profile

doas apk add git

mkdir ~/.config/

git clone https://github.com/tmpk13/lazy-nvim-config.git
cp -r lazy-nvim-config/nvim ~/.config/

doas apk add lazygit
doas apk add neovim

echo """
function n
    
end
""" >> ~/.config/fish/functions/n.fish
