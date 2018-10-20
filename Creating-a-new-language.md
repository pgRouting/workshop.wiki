
**IMPORTANT**
- Only publish on the new language the 100% translated files
- Transifex only has the files in `master` branch
- This instructions are based on the Japanese language
- All instructions & directory trajectories are from the `root` of the repository

# Prepare the Japanese documentation
1. Go to master branch
```
git checkout master
```
2. Download the translation
```
bash tools/transifex/download_translation.sh ja
```
3. Build the Japanese documentation
```
bash tools/transifex/build_translations.sh ja
```
4. Preview the generated translation

The generated documentation can be found on `_build/doc/html/ja`, use your favorite browser

# Add the translation to the workshop site
1. Workshop site is on branch `gh-pages`
```
git checkout gh-pages
```
2. Copy the documentation to the latest version directory
```
cp -r _build/doc/html/ja 2.5
```
3. add, commit & push
```
git add 2.5/ja
git commit -m '<meaningful message>'
git push
```


# When its the first time the language is added for the version
1. Edit the `index.html` and
add the lines to the html list that corresponds: 
```
<li>
     <a class="reference internal" href="2.5/en/index.html">English</a> ,
     <a class="reference internal" href="2.5/ja/index.html">日本語</a>
</li>
```
- Additional languages are added to that section.
2. Repeat step 1 for each `<lang>-index.html` found.
3. Check navigation
- Use your favorite browser to navigate on the local computer
4. add, commit & push
```
git commit -a -m '<meaningful message>'
git push
```

# When its the first time the language is added
1. Edit `index.html` and add the new language,

```
     <p class="rubric">Read me in:</p>
                     <a class="reference internal" href="index.html">English</a>
                     - <a class="reference internal" href="ja-index.html">日本語</a>
                     - <a class="reference internal" href="<lang>-index.html">Language name</a>
```
* Repeat the step for each `<lang>-index.html`

2. Create a new `<lang>-index.html` file (example Japanese)
```
cp index.html ja-index.html
```
3. Update links
- Edit  `ja-index.html` file
- Change `en` to `ja` where it applies, example:
`href="2.5/en/index.html"` -> `href="2.5/ja/index.html"` if `2.5/ja` directory exists.
4. Test navigation
- check navigation using your favorite browser
5. add commit & push
```
git add ja-index.html
git commit -a -m '<meaningful message>'
git push
```
6. Translate manually to Japanese
- Translate  `ja-index.html` file
7. add, commit & push
```
git commit -a -m '<meaningful message>'
git push
```









