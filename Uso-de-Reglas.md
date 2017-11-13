Para generar esta spider se han usado dos reglas para poder recorrer los datos. Esto se conoce como crawl horizanotal (paso a la siguiente pagina) y crawl vertical (recorrer los item de una pagina)

Estas son las reglas usadas:

`  rules = {`
		
	`Rule(LinkExtractor(allow = (), restrict_xpaths = ('//div[@class="pagination"]/a[last()]')), callback='process', process_links= 'appendDummy', follow=True),`

	`Rule(LinkExtractor(allow =(), restrict_xpaths = ('//*[@id="listaglobal"]//a')),`
							`callback = 'parse_item', follow = True)`
	`}`

La primera regla indica donde se encuentra el boton de siguiente para cargar la siguiente dirección a traves de xpath

`Rule(LinkExtractor(allow = (), restrict_xpaths = ('//div[@class="pagination"]/a[last()]')), callback='process', process_links= 'appendDummy', follow=True),`

La segunda regla delimita donde se encuentran los items y la funcion a la que ha de llamar para cada uno


	`Rule(LinkExtractor(allow =(), restrict_xpaths = ('//*[@id="listaglobal"]//a')),`
							`callback = 'parse_item', follow = True)`