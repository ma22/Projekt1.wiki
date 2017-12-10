Kommenteerimiseks valisime DISQUS'i. Selleks oli kõigepealt vaja DISQUS'i lehel kasutaja teha ning valida variandiks _"I want to install Disqus on my site"_. Peale seda järgnesid üsna lihtsad juhised, kuidas lehte registreerida. Sisestada oli vaja näiteks lehe aadress ja ka kategooria, kuhu alla leht kuulub.

![](http://puddlejumper.me/wp-content/uploads/2017/12/image.png)

Seejärel suunas Disqus edasi just Wordpress'i õpetusele. 
See hõlmas uue plugina lisamist, mis kandis "Disqus" nime. Peale plugina paigaldamist pidi sisse logima oma Disqus'i kontoga ja kommenteerimise aktiveerima. Kui see sai tehtud, asendus esialgne kommentaaride sektsioon Disqus'i omaga:

![](http://puddlejumper.me/wp-content/uploads/2017/12/Disqus5.png)

Disqusi lisamine tõi kaasa veidrad metaandmed postitustele, millest tahtsime lahti saada. Selleks avasime "content-single.php" ning arvasime postitustest välja metaandmed, välja arvatud siis filmide ja muusika puhul 'kestvus'.

`//the_meta();`
`if(get_post_custom_values( 'kestvus' )[0]){`
`echo("Kestvus: ".get_post_custom_values( 'kestvus' )[0]);`


