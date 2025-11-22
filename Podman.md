# Podman Notes

<small>_These notes are written in my own words for my own understanding. Multiple sources are involved like websites, LLMs etc_</small>

_22 Nov 2025<br>_
_Saturday_


* A pod can be considered as a namespace and process. Containers are run inside the pods.
* Containers are application code along with depnedencies, runtime config files, storage and everything else needed for an application run
* The concept of containers emerge from chroot command in unix.
* The chroot command if executed in any directory, that directory will act as a root directory. Other file systems cannot be accessed inside the chrooted space. This is a basis of containers
* YAML is a data serialization language. Docker and podman uses yml format for creating podman compose file. 
* Podman compose is a tool that helps for managing multi-container applications.
* Github workflows are also writtern in yml format only
* Keep in mind that, while scaling appliations in cloud, only the same code is being executed at multiple containers. However, the data is shared only.
* This brings in a very important modern design principle where the application and data should be architectured in different layers. 
* In other words, applications should be stateless. The data should be stored in a shared and centralized space.
* The permanent data shouldn’t be writtern in the application space. All the data like logs, metrices should be writtern in different space.
* Deleting a pod shouldn’t be deleting the application data. 
* Permanent big data should be stored in databases like postgres.
* Application files should be stored in Amazon S3, Azure blob kind of spaces. 
* Even caching is centralized in modern architecture. They are stored in redis database. 
* Only the code, environment and dependencies are replicated which are considered as a dynamic data in cloud perspective
* Application should be designed as stateless with state shared data
* Jenkins use a language called Groovy, which is a domain specific language. 
* Podman is linux native, hence mac cannot run pods through podman directly. Hence it creates a lightweight Linux VM which is podman-machine-default
* We can ssh into this lightweight VM. All the pods and containers run inside this VM
* In real world cloud computing, providers give a VM like EC2 instances inside which kubernetes and podman can run. 
* Podman is a container runtime. 

