# Podman Notes

<small>_These notes are written in my own words for my own understanding. Multiple sources are involved like websites, LLMs etc_</small>

_22 Nov 2025<br>_
_Saturday_


* A pod can be considered as a namespace and process. Containers are run inside the pods.
* Containers are application code along with depnedencies, runtime config files, storage and everything else needed for an application run
* The concept of containers emerge from chroot command in unix.
* The chroot command if executed in any directory, that directory will act as a root directory. Other file systems cannot be accessed inside the chrooted space. This is a basis of containers
