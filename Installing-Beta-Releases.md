During development, interim beta releases are made available as VSIXs here: https://github.com/DomiR/vscode-regreplace/releases. If you wish to install a beta release, please follow these steps:

#### Uninstalling a previously-installed extension

When installing a beta release, it's a good idea to remove any previous versions of the extension. You can do this like so:

1. Open Visual Studio Code and select View->Extensions from the menu to display the Extensions pane.
2. In the Extensions pane, locate the extension and click the little 'gear' icon next to it. From the drop-down menu, select 'Uninstall'.
3. Visual Studio Code will ask if you are sure that you want to uninstall the extension. Click "OK" on this prompt.
4. In the Extensions pane, a button will appear next to the extension that reads, "Reload". Click this to cause Visual Studio Code to reload without the extension installed. Visual Studio Code will ask you whether you are certain whether you wish to reload. Click "OK" to confirm.

#### Installing a beta release of the extension

First, find the release that you wish to install at https://github.com/DomiR/vscode-regreplace/releases. Then, download the `.vsix` file for that release to your machine. Use the following steps to install the `.vsix` into Visual Studio Code.

1. Open Visual Studio Code and select View->Extensions from the menu to display the Extensions pane.
2. Click the `...` at the top-right corner of the Extensions pane and select "Install from VSIX..." on the menu that appears.

   ![Install from VSIX](images/install-from-vsix.png)

3. Locate the `.vsix` file you download and click "Open".
4. Visual Studio Code will prompt you to restart to enable the extension. Click "Restart" to confirm.

#### Note
This was lifted from https://github.com/OmniSharp/omnisharp-vscode/wiki/Installing-Beta-Releases, thanks for the writeup!