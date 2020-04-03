# Installation

Following steps explain how to install the telepresense with Verloop's patch.

1. First install the publicly available telepesense build, we do this so that it will also install the system required dependencies as well - https://www.telepresence.io/reference/install
2. Create a Python 3 virtual environment
3. Clone this repo and switch to `verloop_master` branch. I keep this repo at `~/telepresence_verloop`
4. Install telepresence by providing an prefix, which says where to install, e.g:
```
PREFIX=usr/local ./install.sh
```
5. The final build will be at:     
```
~/telepresence_verloop/usr/local/bin/telepresence
```
6. Add this environment variable to your bash/zsh profile:
```
export TELEPRESENCE_VERSION=0.103
```
7. Now you can run it from the full path. e.g.:
```
~/telepresence_verloop/usr/local/bin/telepresence --mount=false --also-proxy=10.0.0.0/8 --run zsh
```
Use `zsh` or `bash` depending upon what you're using.

If you don't see any errors, you're done!

## Windows

Telepresence will not work unless your Windows is compatible with [WSL 2](https://docs.microsoft.com/en-us/windows/wsl/wsl2-install)

# Troubleshooting

1. Make sure the `kubectl` versions on client and server are the same. You can check this with `kubectl version`.
2. We've seen some issues with the client version 18+, in that case downgrade `kubectl` with following steps,
    1. Download the intended version of `kubectl` and make it executable
    ```
    curl -LO https://storage.googleapis.com/kubernetes-release/release/v1.15.9/bin/linux/amd64/kubectl
    chmod +x ./kubectl
    ```
    1. See where's `kubectl` currently located, move it there
    ```
    $ which kubectl
    /usr/bin/kubectl
    ```
    1. Replace executable
    ```
    sudo mv ./kubectl /usr/bin/kubectl 
    ```
