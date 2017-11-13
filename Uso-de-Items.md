Nuestras spider se han valido del uso de items para rellenar los csv. Para ello se ha rellenado la clase Items


`import scrapy`


`class ImdbItem(scrapy.Item):`
    `# define the fields for your item here like:`
    `ranking = scrapy.Field()`
    `titulo = scrapy.Field()`
    `anyoEstreno = scrapy.Field()`
    `puntuacionIMDB = scrapy.Field()`
    `director = scrapy.Field()`
    `guionistas = scrapy.Field()`
    `duracion = scrapy.Field()`
    `sinopsis = scrapy.Field()`
    `generos = scrapy.Field()`
    `enlace = scrapy.Field()`

Donde se ha declarado los campos del item. Para llenar estos items se ha realizado en la clase de spider como vemos a continuación

`            item = ImdbItem()`
            `item['titulo'] = sel.xpath('td[2]/a/text()').extract()[0].strip()`
            `item['puntuacionIMDB'] = sel.xpath('td[3]/strong/text()').extract()[0].strip()`
            `item['ranking'] = re.match(r'(^[0-9]+)',sel.xpath('td[2]/text()').extract()[0].__str__().strip()).group(1)`
            `item['anyoEstreno'] = sel.xpath('normalize-space(td[2]/span/text())').extract()[0].strip()`
            `item['enlace'] = "http://imdb.com"+sel.xpath('td[2]/a/@href').extract()[0]`
