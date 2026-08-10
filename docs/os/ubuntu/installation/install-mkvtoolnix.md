# MKVToolNix

## Installation Steps

* Open Terminal
* Add GPG keys

```bash
sudo wget -O /etc/apt/keyrings/gpg-pub-moritzbunkus.gpg https://mkvtoolnix.download/gpg-pub-moritzbunkus.gpg
```

* Add to APT sources

```bash
sudo touch /etc/apt/sources.list.d/mkvtoolnix.download.list
```

* Open the file and paste the below content

```bash
sudo vi /etc/apt/sources.list.d/mkvtoolnix.download.list
```

```txt
deb [arch=amd64 signed-by=/etc/apt/keyrings/gpg-pub-moritzbunkus.gpg] https://mkvtoolnix.download/ubuntu/ noble main
deb-src [arch=amd64 signed-by=/etc/apt/keyrings/gpg-pub-moritzbunkus.gpg] https://mkvtoolnix.download/ubuntu/ noble main 
```

* Update APT repository

```bash
sudo apt update
```

* Install MKVToolNix

```bash
sudo apt install mkvtoolnix mkvtoolnix-gui
```

## References

1. <https://mkvtoolnix.download/downloads.html#ubuntu>
