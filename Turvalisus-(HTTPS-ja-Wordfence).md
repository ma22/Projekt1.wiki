Veebilehe muutsime turvalisemaks luues https protokolli, mille käigus erilisi probleeme ei tekkinud. Https’i rakendamiseks kasutasime Heidi (2016) kirjutatud juhendit “How to Secure Apache with Let’s Encrypt on Ubuntu 16.04“.

![](http://puddlejumper.me/wp-content/uploads/2017/12/HTTPS.png)

Teiseks turvalisuse meetmeks installeerisime Wordfence teegi, mis sisaldab tulemüüri, _brute force protection_'it ning pidevat skänneerimist. Lisaks tuvastab Wordfence potentsiaalseid turvariske ning teatab nendest adminitele e-maili kaudu. 

![](http://puddlejumper.me/wp-content/uploads/2017/12/Wfence1.png)

Midagi keerulist selle käivitamiseks ei pidanud tegema - installeerides käivitati automaatselt tulemüür ning graafikuga ettenähtud skänneering. Muidu on võimalik veel blokeerida kindlaid IP aadresse ning jälgida veebisaidi liiklust, kuid antud juhul piisas ka tulemüürist ning skänneeringust.

![](http://puddlejumper.me/wp-content/uploads/2017/12/Firewall.png)

Kasutatud kirjandus:

Heidi, E. (2016). How to Secure Apache with Let’s Encrypt on Ubuntu 16.04. Loetud aadressil https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-16-04