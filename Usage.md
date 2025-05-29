# Usage
Now you have installed kpm, how do you use it?

## Sync (Downloading)
The -S argument tells kpm to install the package you select. It will search through all package lists specified in MIRRORS_CONF (by default, /etc/kpm/kpm_mirrors.conf).
When it finds the package you selected, it will download it from the corresponding source and run the  provided ‘install.sh’ script.

## Remove
The -R argument tells kpm to uninstall the package you select. It will search through INSTALLED_LIST (/mnt/us/kpm/package_list.conf). When it finds the package you selected, it will run the corresponding ’uninstall.sh’ script in the packages directory (/mnt/us/kpm/packages/)

## Query
The -Q argument has 2 sub-arguments: -l and -r. -l tells kpm to query the local, installed packages from the package list. -r tells kpm to query remote packages defined in MIRROR_LIST. Providing no package will just return all packages.