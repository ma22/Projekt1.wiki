A-b testimise jaoks otsustasime kasutada heatmap'i, mis näitab kasutajate liikumist meie veebilehel. Selleks lõime konto veebisaidil hotjar.com, kus juhiseid järgides saime kätte ühe koodi, mille pidime oma sisseehitatud redaktorisse header.php alla lisama.

Kood:

`<!-- Hotjar Tracking Code for https://puddlejumper.me -->`
`<script>`
    `(function(h,o,t,j,a,r){`
        `h.hj=h.hj||function(){(h.hj.q=h.hj.q||[]).push(arguments)};`
        `h._hjSettings={hjid:718695,hjsv:6};`
        `a=o.getElementsByTagName('head')[0];`
        `r=o.createElement('script');r.async=1;`
        `r.src=t+h._hjSettings.hjid+j+h._hjSettings.hjsv;`
        `a.appendChild(r);`
    `})(window,document,'https://static.hotjar.com/c/hotjar-','.js?sv=');`
`</script>`

Kood lisatud, on võimalik Hotjar keskkonnas jälgida kasutajate liikumist:

![](http://puddlejumper.me/wp-content/uploads/2017/12/heatermap.png)