# ldap_lab - репозиторий для развёртывания лабораторного стенда по выполненному ДЗ LDAP, централизованная аутентификация и авторизация

Для развёртываний используйте команды:

```
git clone https://github.com/kosogoroff/ldap_lab.git
cd ldap_lab
vagrant up
```

Для создания репозитория использовались команды:

```
[admin_insta11@mv334 ldap_lab]$ git init
подсказка: Using 'master' as the name for the initial branch. This default branch name
подсказка: is subject to change. To configure the initial branch name to use in all
подсказка: of your new repositories, which will suppress this warning, call:
подсказка: 
подсказка: 	git config --global init.defaultBranch <name>
подсказка: 
подсказка: Names commonly chosen instead of 'master' are 'main', 'trunk' and
подсказка: 'development'. The just-created branch can be renamed via this command:
подсказка: 
подсказка: 	git branch -m <name>
Инициализирован пустой репозиторий Git в /home/admin_insta11/ldap_lab/.git/
[admin_insta11@mv334 ldap_lab]$ 
[admin_insta11@mv334 ldap_lab]$ git add .
[admin_insta11@mv334 ldap_lab]$ 
[admin_insta11@mv334 ldap_lab]$ git commit -m "first commit"
[master (корневой коммит) bd61614] first commit
 6 files changed, 109 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 README.md
 create mode 100644 Vagrantfile
 create mode 100644 ansible/hosts
 create mode 100644 ansible/provision.yml
 create mode 100644 ansible/templates/hosts.j2
[admin_insta11@mv334 ldap_lab]$ 
[admin_insta11@mv334 ldap_lab]$ git branch -M main
[admin_insta11@mv334 ldap_lab]$ 
[admin_insta11@mv334 ldap_lab]$ git remote add origin https://github.com/kosogoroff/ldap_lab.git
[admin_insta11@mv334 ldap_lab]$ 
[admin_insta11@mv334 ldap_lab]$ git push -u origin main

(gnome-ssh-askpass:582844): dbind-WARNING **: 03:00:41.646: Couldn't connect to accessibility bus: Empty address ''

(gnome-ssh-askpass:582862): dbind-WARNING **: 03:00:46.681: Couldn't connect to accessibility bus: Empty address ''
Перечисление объектов: 10, готово.
Подсчет объектов: 100% (10/10), готово.
При сжатии изменений используется до 24 потоков
Сжатие объектов: 100% (7/7), готово.
Запись объектов: 100% (10/10), 2.12 КиБ | 724.00 КиБ/с, готово.
Total 10 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/kosogoroff/ldap_lab.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
[admin_insta11@mv334 ldap_lab]$ 
```
