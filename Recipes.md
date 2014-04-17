## Gulp

To use `exorcist` in [gulp](https://github.com/gulpjs/gulp) with [gulp-browserify](https://github.com/deepak1556/gulp-browserify), you must wrap the `exorcist` call using [vinyl-transform](https://www.npmjs.org/package/vinyl-transform) like so:

    var gulp = require('gulp'),
      browserify = require('gulp-browserify'),
      transform = require('vinyl-transform'),
      exorcist = require('exorcist'),
      concat = require('gulp-concat');
    
    gulp.task('browserify', function () {
      gulp
        .src('src/app.js')
        .pipe(browserify({ debug: true }))
        .pipe(transform(function () { return exorcist('dist/script.map'); }))
        .pipe(concat('script.js'))
        .pipe(gulp.dest('./dist'));
    });
    
    gulp.task('default', ['browserify']);
