Welcome to the file-system wiki!

Requirements:

- node.js(stable release)
- python (stable release)
- virtualenv (install through homebrew or other package manager)

Setup:
- clone repo
- within fs-server directory, run `npm install`
- after install is completed, run `npm start ../fs-test`
- your server is now running!
- copy your 'allowed directories' output, within the single quotes

- in a new terminal tab, open the fs-client directory
- run the setup script, `./setup.sh`
- you can now run the utility with the following command syntax:

`python main.py --host [$CONFIGURED_HOST or Default: 0.0.0.0] --port [$CONFIGURED_PORT or Default: 8765] [list|read|write|search|create_dir] --path [$COPIED_PATH_FROM_SERVER]`