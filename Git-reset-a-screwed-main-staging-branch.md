Use with caution
```
git checkout staging
git pull
git log -10 --pretty=oneline
```

Which outputs:
```
6e5b2c78a50a71d2a2f8b38526384f1585209ab4 (HEAD -> staging, origin/staging) Fix Swftaid typo (#116)
f749bf76d3e662b2ecbe54eca19a384a756d8a19 Add new hash to CSP
2cad0039d45403af579d2bc49cdc936031fa33b5 Add question mark
12e3bdbfbc394586bccea45b9e411645d87add4a Update README.md (#114)
0e5aa851a090a71fa91441d834fbb8c5c848de73 EN-4069 Improve performance on /info page (#112)
d18374f6655e91ed1cac8be0187c5951f18a0534 Remove info@swiftaid.co.uk from contact page
473632f615c25f545219824e170baf6819c154ff Update comic-relief.md
2497684714184a3b7688e5a1cba9bc2055bae261 Merge branch 'charitypage-update-des428' into staging
643c2b3fb827347c375f25152bd0b62ad003369c Update comic-relief.md
2e4ecad3119b4277870497fa56bc40c84c9b81c9 Updated Comic Relief Blog Image
```

Note down the commit hash you want master to be at, in this case 6e5b2c78a50a71d2a2f8b38526384f1585209ab4
and run:
```
git update-ref -m "reset master branch to match staging" refs/heads/master 6e5b2c78a50a71d2a2f8b38526384f1585209ab4
git push --force
```

You might also need to do:
```
git checkout master
git push --force
```