# Nginx educativo con Ansible
Requisitos: Ansible en Linux, WSL o contenedor; no requiere acceso a hosts remotos.
Validación desde la raíz del repositorio:
ansible-playbook -i ansible/inventory/lab.ini ansible/playbooks/nginx.yml --syntax-check
ansible-lint ansible/playbooks/nginx.yml
No ejecutar tareas: el inventario localhost no es un entorno aislado.
