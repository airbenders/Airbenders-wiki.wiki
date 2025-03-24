**Not:** Aşağıda anlatılan yöntem `git filter-branch` kullanmaktadır. An itibariyle kesinlikle [`git-filter-repo`](https://github.com/newren/git-filter-repo) kullanmayı öneririm. Eski yöntemi kıyaslamak isterseniz okumaya devam edebilirsiniz.

---

Repoda fazla yer kaplayan ikili dosyaları silmek indirme boyutunu küçültmüyor.
Bunun için bu dosyaları geçmişten de temizlemek gerekiyor.

- Bu linke tıklayarak reponun **boyutunu** kontrol edebilirsin:
  [repolar](https://github.com/settings/repositories)

- Windows kullanıcılarının [Git](https://git-scm.com/downloads) indirmeleri gerekiyor.

- Linux komutlarını Windows'ta çalıştırmak için [Cygwin](https://cygwin.com/install.html) kullanılabilir.
  (`git` için değil ama büyük dosyaları sıraladığımız komut için gerekli.)

Faydalanılan linkler:
<br> [GitHub Dosyaları Silme](https://help.github.com/en/github/authenticating-to-github/removing-sensitive-data-from-a-repository#using-filter-branch)
<br> [Git büyük dosyaları tespit kodu](https://stackoverflow.com/questions/10622179/how-to-find-identify-large-commits-in-git-history#answer-42544963)

Önemli adımlar:

- Tüm işlemleri reponun bulunduğu klasörde gerçekleştiriyoruz.
  <br> Reponun başta **`--depth 1` ile indiril*me*diğinden** emin ol.

      $ cd /path/to/Repository

- Büyük dosyaları sıralayıp neleri sileceğimize bakıyoruz.

      $ git rev-list --objects --all \
        | git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' \
        | sed -n 's/^blob //p' \
        | sort --numeric-sort --key=2 \
        | cut -c 1-12,41- \
        | $(command -v gnumfmt || echo numfmt) --field=2 --to=iec-i --suffix=B --padding=7 --round=nearest

- `filter_branch` komutu ile silmek istediğimiz dosyanın yolunu belirtiyoruz.
  <br> `-rf` kısmına dikkat! `--cached` komutunu da kullanmadık!
  <br> **Tüm silinecek dosyaları tek seferde art arda sıralamak gerekiyor.**
  <br> Wildcard kullanmak mümkün (`path/to/*.pdf`).
  <br> **`SPECIFY_PATH_HERE`** yerine mesela `*.pdf *.png` yazılabilir.

      $ git filter-branch --force --index-filter \
        "git rm -rf --ignore-unmatch SPECIFY_PATH_HERE" \
        --prune-empty --tag-name-filter cat -- --all

- Bu aşamada bir sorun çıkarsa bir sonraki adıma geçmeden yerel değişiklikleri temizleyin.

      $ git fetch origin
      $ git reset --hard origin/master

- Şimdi yer kaplayan kısımları silebiliriz. Yerel repodan referansları kaldırmak için

      $ git for-each-ref --format="delete %(refname)" refs/original | git update-ref --stdin
      $ git reflog expire --expire=now --all
      $ git gc --prune=now

  Bunu yazdıktan sonra eğer bir hata olduğunu fark edersen `git clone` diyerek temiz bir repoda baştan çalışmaya başlamalısın.

- Her şeyi doğru yaptığından eminsen **force push** yapabilirsin.

      $ git push origin --force --all

- Branch varsa onları da pushlamak gerekiyor.

      $ git checkout existing_branch_name
      $ git push origin --force --all

- `.gitignore` dosyasını düzenleyerek bu dosyaların sonradan eklenmesini önleyebiliriz.
