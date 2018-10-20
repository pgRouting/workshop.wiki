
**IMPORTANT**
- Only publish on the new language the 100% translated files
- Transifex only has the files in `master` branch


This instructions are based on the Japanese language

# go to master branch
```
git checkout master
```
# Download and review the translation
## Download the Japanese translations
From the root of the repository
```
bash tools/transifex/download_translation.sh ja
```
## Build the Japanese documentation
```
bash tools/transifex/build_translations.sh ja
```
## Preview the generated translation
The generated documentation can be found on `_build/doc/html/ja`, Use your favorite browser

# Add the translation to the workshop site
```
git checkout gh-pages
```
## Copy the documentation to the latest version directory
```
cp -r _build/doc/html/ja 2.5
```
## add, commit & push
```
git add 2.5/ja
git commit -m '<meaningful message>'
git push
```


# If is first time the language is added for that 2.5 version
## Edit the `index.html`
If its the first additional language, add the lines to the html list that corresponds to the version: 
```
<li>
     <a class="reference internal" href="2.5/en/index.html">English</a> ,
     <a class="reference internal" href="2.5/ja/index.html">日本語</a>
</li>
```
- Additional languages are added to that section.
- Do the same for each `<lang>-index.html` found.

# Create a new `<lang>-index.html` file

```
cp index.html ja-index.html
```
- Translate manually to Japanese
- Change `en` to `ja` where it applies








