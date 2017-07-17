# Welcome to the gulp-exemple wiki!
Gulp.js est ce que nous appelons un JavaScript Task Runner, c'est Open Source et disponible sur GitHub. Il vous aide à automatiser des tâches répétitives telles que la minification, la compilation, les tests unitaires, la distribution, etc. Gulp.js ne révolutionne pas l'automatisation mais la simplifie énormément.

Aujourd'hui, l'écosystème d'automatisation Web est dominé par Grunt.js (qui est un excellent outil BTW), mais dernièrement Gulp.js devient plus tendance et bientôt dépassera Grunt.js (selon la popularité de GitHub, aka "stars": 7900 pour Grunt.js et 6250 pour Gulp.js).
![](https://julienrenaux.fr/wp-content/uploads/2014/05/gulp.png)
# Installation
Utilisez les options -g pour installer Gulp globalement sur votre machine.
* npm install -g gulp
* npm init (_installera le fichier json pour vérifier les taches_)
* npm install --save-dev gulp-minify-css (génère gulpfile.js)
* Dans ce fichier nous allons saisir le script suivant qui servira de tache.
```js
// inclure l'extension
var gulp = require('gulp')
, minifyCss = require("gulp-minify-css");
 
// ajoute la tache
gulp.task('minify-css', function () {
    gulp.src('./Css/one.css') // chemin du fichier
    .pipe(minifyCss())
    .pipe(gulp.dest('path/to/destination'));//dossier de destination
});
```
Dans le terminal faire un Run :<br>
<pre>
gulp minify-css
</pre>
Référence blog : https://julienrenaux.fr/2014/05/25/introduction-to-gulp-js-with-practical-examples/