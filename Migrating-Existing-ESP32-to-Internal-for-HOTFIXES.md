## Update Origin and Add Upstream

```
git remote add upstream git@github.com:espressif/esp-idf.git
git remote remove origin
git remote add origin git@github.com:silverfallscapital/esp-idf.git
git reset --hard HEAD~2
git pull
```

## Checkout Specific HOTFIX

```
git checkout origin/hotfix_v5.5.1_1
```
