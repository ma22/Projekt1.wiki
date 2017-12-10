Esmalt installeerisime "Custom Post Type"-nimelise teegi (CPT), mis võimaldab veebisaidile lisada Post Type'e ning taksonoomiaid. 

![](http://puddlejumper.me/wp-content/uploads/2017/12/CPT1.png)

Selleks, et CPT'ga uusi Post Type luua, on vaja avada menüüst "add/edit post types" ning määratleda loodava post type'i kirjeldavad andmed. Järgmisena tuleks "edit post types" all kindlaks määrata, et oleks valitud "Custom fields", mis võimaldab lisada postitustele eriväljad ning et "built in taxonomies" all oleks valitud "categories (WP Core)".

![](http://puddlejumper.me/wp-content/uploads/2017/12/CPT2.png) 

Samuti lõime ühe taksonoomia, nimega "Arvustused", kuhu alla me lisasime "Muusika arvustused" ja "Filmide arvustused" post type'id. Selleks võtsime lahti "add/edit taxonomies" ning määratlesime kirjeldavad andmed ja lisasime post type'id. 

![](http://puddlejumper.me/wp-content/uploads/2017/12/CPT3.png)

Seoses eriväljadega tekkis meil üks probleem. Nimelt hakkasid eriväljad automaatselt ilmuma ka blogipostitustele. Selle probleemi lahendamiseks kasutasime mallis sisseehitatud redaktorit, milles lisasime "blog-bottom-header"'i alla 

` if ( ! empty( $custom_blog_archive_title ) && is_home() ) {`
 						`echo '<h2>' . esc_html( $custom_blog_archive_title ) . '</h2>';`
 					`} else {`
 						`$archive_title = get_the_archive_title();`
 						`$archive_title = explode(":", $archive_title);`
 						`echo '<h2>' . esc_html( $archive_title[1] ) . '</h2>'; `

Ekraanitõmmis ühest Post Type kategooria all olevast postitusest, milles on määratud eriväljana kestvus:

![](http://puddlejumper.me/wp-content/uploads/2017/12/CPT4.png)
