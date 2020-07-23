Repoda fazla yer kaplayan ikili dosyaları silmek indirme boyutunu küçültmüyor.
Bunun için bu dosyaları geçmişten de temizlemek gerekiyor.

- Bu linke tıklayarak reponun boyutunu kontrol edebilirsin:
[repolar](https://github.com/settings/repositories)

- Windows kullanıcılarının [Git](https://git-scm.com/downloads) indirmeleri gerekiyor.

- Linux komutlarını Windows'ta çalıştırmak için [Cygwin](https://cygwin.com/install.html) kullanılabilir.
(büyük dosya tespiti için)

Faydalanılan linkler:
<br>
[GitHub Dosyaları Silme](https://help.github.com/en/github/authenticating-to-github/removing-sensitive-data-from-a-repository#using-filter-branch)
<br>
[Git büyük dosyaları tespit kodu](https://stackoverflow.com/questions/10622179/how-to-find-identify-large-commits-in-git-history#answer-42544963)

Önemli adımlar:

- Tüm işlemleri reponun bulunduğu klasörde gerçekleştiriyoruz.
```
    $ cd /path/to/Repository
```
- Büyük dosyaları sıralayıp neleri sileceğimize bakıyoruz.
```
    $ git rev-list --objects --all \
      | git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' \
      | sed -n 's/^blob //p' \
      | sort --numeric-sort --key=2 \
      | cut -c 1-12,41- \
      | $(command -v gnumfmt || echo numfmt) --field=2 --to=iec-i --suffix=B --padding=7 --round=nearest
```
- `filter_branch` komutu ile silmek istediğimiz dosyanın yolunu belirtiyoruz.
**`-rf` kısmına dikkat! `--cached` komutunu da kullanmadık!
Tüm silinecek dosyaları tek seferde art arda sıralamak gerekiyor.**
Wildcard kullanmak mümkün (`path/to/*.pdf`).
```
    $ git filter-branch --force --index-filter \
      "git rm -rf --ignore-unmatch SPECIFY_PATH_HERE" \
      --prune-empty --tag-name-filter cat -- --all
```
- Bu aşamada bir sorun çıkarsa bir sonraki adıma geçmeden yerel değişiklikleri temizleyin.
```
    $ git fetch origin
    $ git reset --hard origin/master
```
- Her şeyi doğru yaptığından eminsen **force push** yapabilirsin.
```
    $ git push origin --force --all
```
- Yerel repodan referansları kaldırmak için
```
    $ git for-each-ref --format="delete %(refname)" refs/original | git update-ref --stdin
    $ git reflog expire --expire=now --all
    $ git gc --prune=now
```
- `.gitignore` dosyasını düzenleyerek bu dosyaların sonradan eklenmesini önleyebiliriz.
` *.pdf ` gibi.
