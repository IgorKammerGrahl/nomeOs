# nomeOs

Distro Linux pessoal baseada em [bootc](https://github.com/bootc-dev/bootc), criada a partir do [ublue-os/image-template](https://github.com/ublue-os/image-template).

- Base: `ghcr.io/ublue-os/kinoite-main:45` (Fedora 45, KDE Plasma)
- Imagem: `ghcr.io/igorkammergrahl/nomeos:latest`, publicada e assinada pelo GitHub Actions a cada push na `main` e uma vez por dia

Os comandos abaixo funcionam em fish.

## Build local

Dependências no Arch/CachyOS:

```fish
sudo pacman -S --needed podman just jq qemu-desktop edk2-ovmf
```

```fish
just build
```

## Testar em VM

O `disk_config/disk.toml` não cria usuário. Para conseguir entrar na sessão, crie um `disk_config/disk.local.toml`, que está no `.gitignore`, com um usuário de teste:

```fish
cp disk_config/disk.toml disk_config/disk.local.toml
chmod 600 disk_config/disk.local.toml
set hash (openssl passwd -6)
printf '\n[[customizations.user]]\nname = "teste"\npassword = "%s"\ngroups = ["wheel"]\n' $hash >> disk_config/disk.local.toml
```

Gere o disco com essa config e suba a VM (4G é a memória da VM):

```fish
just _build-bib localhost/nomeos latest qcow2 disk_config/disk.local.toml
just spawn-vm 0 qcow2 4G
```

`just build-qcow2` faz o mesmo disco, mas sem o usuário de teste.

## Instalar em um sistema bootc

```fish
sudo bootc switch ghcr.io/igorkammergrahl/nomeos:latest
systemctl reboot
```

Para voltar à imagem anterior: `sudo bootc rollback`.

## Verificar a assinatura

```fish
cosign verify --key cosign.pub ghcr.io/igorkammergrahl/nomeos:latest
```

O `bootc switch` acima não checa a assinatura sozinho. A verificação é manual por enquanto.
