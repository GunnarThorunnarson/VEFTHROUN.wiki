#### Skipulag
- [Github Project managment](https://github.com/features/project-management/)
- [Scrum]()


#### Vinnuflæði

Gitflow vinnuflæði.

![Skýringarmynd af Gitflow](https://github.com/GunnarThorunnarson/VEFTHROUN/blob/master/myndir/Gitflow.svg)

Þessi mynd sýnir virkni Gitflow. Eitt `main` branch heldur utan um stable útgáfu appsins hverju sinni. `develop` branch-ið er uppfært þegar eiginleikar (`feature` eða `bugfix`) eru tilbúin. `feature` branch verða búin til þegar einhver vill prófa að bæta einhverju nýju við og ef það virkar vel verður það merge-að `develop` branchinu. Þegar tími er til kominn eru búin til `release` sem eru sameinuð við `master` branch-ið.