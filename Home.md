# Installation

Following steps explain how to install the telepresense with Verloop's patch.

1. First install the publicly available telepresense build (now referred as legacy), we do this so that it will also install the system required dependencies as well - https://www.telepresence.io/reference/install

        brew install --cask osxfuse
        brew install datawire/blackbird/telepresence-legacy
Note: **`osxfuse` has been succeeded by `macfuse` as of version 4.0.0. ([Cask Source](https://formulae.brew.sh/cask/osxfuse))**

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

1. Output of `kubectl version` and `gcloud version`,
```
$kubectl version
Client Version: version.Info{Major:"1", Minor:"15", GitVersion:"v1.15.9", GitCommit:"2e808b7cb054ee242b68e62455323aa783991f03", GitTreeState:"clean", BuildDate:"2020-01-18T23:33:14Z", GoVersion:"go1.12.12", Compiler:"gc", Platform:"darwin/amd64"}
Server Version: version.Info{Major:"1", Minor:"15+", GitVersion:"v1.15.9-gke.24", GitCommit:"39e41a8d6b7221b901a95d3af358dea6994b4a40", GitTreeState:"clean", BuildDate:"2020-02-29T01:24:35Z", GoVersion:"go1.12.12b4", Compiler:"gc", Platform:"linux/amd64"}

$gcloud version
Google Cloud SDK 285.0.1
bq 2.0.55
core 2020.03.17
gsutil 4.48
kubectl 2020.02.07
```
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
3. Some linux distributions which have nss-mdns version lesser than 0.11 will not be able to resolve kubernetes fully qualified name like `<servicename>.<namespace>.svc.cluster.local`.

    1. Run the below command
    ```
    cat /etc/nsswitch.conf  | grep hosts
    ```

    2. Check your nss configuration. If it returns this output : `hosts:          files mdns4_minimal 
    [NOTFOUND=return] dns myhostname`, then your mdns is not able to resolve `.local `domains and returning 
    `NOTFOUND` error. Remove the `[NOTFOUND=return]` from the file `nssswitch.conf` and DNS resolution for your 
    service should work fine. 
    If you want to look deeper into to the issue 
    [.local name resolution doesn't work with many mDNS configurations on GNU/Linux](https://github.com/datawire/teleproxy/issues/60)
    

 