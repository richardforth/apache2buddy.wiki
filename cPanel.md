cPanel is not supported.

It provides a custom / compiled for source version of apache that I am not able to predict where certain files are going to be, though several pull requests have integrated code that "makes it work" on cPanel systems, it remains unsupported, and never will be supported.

The main reason for this is that it is licensed software, and it either uses its own version of apache and / or builds it from source, instead of using standard apache packages from yum  / apt repos.