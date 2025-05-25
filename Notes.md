# Bash Scripting ![image](https://github.com/user-attachments/assets/a113e830-69cc-4628-9fb2-06fd1e805d04)
        --This is the Bash section--
        # Used to check if a PROGRAM is installed
        if ! command -v PROGRAM 2>&1 >/dev/null 
        then
            echo "PROGRAM could not be found or is not installed "
            exit 1
        fi
        ##
        
        # Bash if statements | can be nested
        if [ condition ]; then
            command
        else
            command
        fi
        ##
        
        # Bash if directory exists
        if [ -d /path/to/directory ]; then
            echo "Directory exists."
        else
            echo "Directory doesn't exist."
        fi
        ##
        
        # Bash if directory doesnt exist
        if [ ! -d /path/to/directory ]; then
            echo "Directory doesn't exist."
        else
            echo "Directory exists."
        fi
        # More info available at https://linuxsimply.com/bash-scripting-tutorial/conditional-statements/if/check-if-directory-exists/
        ## NEXT ##

# Vim/Nvim ![image](https://github.com/user-attachments/assets/dd96f68a-2755-4097-8396-196b73417d66)
        --This is the Vin/Nvim section--
        # Create file in vim :Ex (vim file explorer) | might be useable elsewhere
        :!touch FILENAME
        
        # File explorer
        :Ex

        # Edit between

        ci' - change inside the single quotes
        ci" - change inside the single quotes
        ciw - change inside a word
        ci( - change inside parentheses
    
        # Command effects all lines
        :%
        
        # Copy to clipboard
        :y+

        # These can be combined | :%y+ = yank all to clipboard
        
        # TonyBanters repo for nvim binds
        https://github.com/tonybanters/Nvim
        ## NEXT ##

# Fish Shell ![image](https://github.com/user-attachments/assets/6cb252f1-3625-488c-8ecb-cfd69608d7d9)

        --This is the Fish Shell section--
        # Change theme using .theme file
        fish_config theme save "THEMENAME"
        ## NEXT ## 

# Nix/Nixos ![image](https://github.com/user-attachments/assets/ae2fb06c-722d-438a-8681-3bccabc96598)
        --This is the Nix/Nixos section--
        # Nix overrides for custom package source
        environment.systemPackages  = [
          (pkgs.emacs.overrideAttrs (oldAttrs: {
            name = "emacs-25.0-pre";
            src = /path/to/my/emacs/tree;
          }))
        ];
        # This allows for custom packages versions | There should be way to have it pull from github for source

        # Make Nix override global | any programs that depend on package will use custom instead
        # From https://nlewo.github.io/nixos-manual-sphinx/configuration/customizing-packages.xml.html 
        ## NEXT ##


