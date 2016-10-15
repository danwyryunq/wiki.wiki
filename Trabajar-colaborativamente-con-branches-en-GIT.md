```
git branch # para chequear 

# git branch
# * develop


git branch user_story_1     # crea el nuevo branch
git checkout user_story_1   # me pone a trabajar en el branch en el que creé
```

Haces todos los cambios que querés...

```
git add .
git commit -m " sarasasasasa "
git push origin user_story_1
```

Mergear en el branch principal si todo anduvo bien 
```
git checkout develop 
git merge user_story_1
```

Borrar el branch una vez mergeado
```
git branch -d user_story_1
git push origin develop
git push origin --delete user_story_1

Sos un genio
```