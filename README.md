# Laboratori Git i GitHub
Modificacion Github 
## Part 1 - Preparació
Creació i inicialització del repositori local:
```bash
mkdir laboratori-git
cd laboratori-git
git init
```
## Part 2 – Working Directory, Staging Area i Local Repository
Creació de l'arxiu `README.md`, comprovació de l'estat i primer commit:
```bash
echo "# Laboratori Git i GitHub" > README.md
git status
git add README.md
git commit -m "Primer commit: afegeixo README.md"
```
![Primer commit](imagenes/part2.png)
## Part 3 - Connexió amb GitHub
Creació del repositori remot a GitHub i pujada dels canvis locals:
```bash
git remote add origin https://github.com/Luigimb/laboratori-git.git
git branch -M main
git push -u origin main
```
![Repositori a GitHub](imagenes/part3.png)
![Push a GitHub](imagenes/part3-2.png)
## Part 4 - Git pull
Modificació de l'arxiu directament des de la interfície web de GitHub:
![Edició a GitHub](imagenes/part4.png)
## Part 5 - Mostrant l’historial
Descàrrega dels canvis remots i visualització de l'historial de commits:
```bash
git pull origin main
git log --oneline
```
![Git pull i historial](imagenes/part5.png)
