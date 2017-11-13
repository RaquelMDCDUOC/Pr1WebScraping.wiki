Este archivo se encargara de parsear los datos al formato que queramos. En este caso se ha usado csv. Se pueden encontrar distintos ejemplos para scrapy para poder realizarlo. nosotras hemos usado el siguiente

`import scrapy`
`from scrapy import signals`
`from scrapy.exporters import CsvItemExporter`
`from scrapy.exceptions import DropItem`
`from scrapy import Request`
`import csv`

`class CarteleraPipeline(object):`
    `def process_item(self, item, spider):`
        `return item`

    `@classmethod`
    `def from_crawler(cls, crawler):`
        `pipeline = cls()`
        `crawler.signals.connect(pipeline.spider_opened, signals.spider_opened)`
        `crawler.signals.connect(pipeline.spider_closed, signals.spider_closed)`
        `return pipeline`

    `def spider_opened(self, spider):`
        `file = open('%s_items.csv' % spider.name, 'w+b')`
        `self.files[spider] = file`
        `self.exporter = CsvItemExporter(file)`
        `self.exporter.fields_to_export = ['titulo' , 'tituloOriginal' , 'anyo' , 'pais' , 'duraccion' , 'presupuesto' , `
        `'genero' , 'estudio' , 'distribuidora' , 'ranking' ]`
        `self.exporter.start_exporting()`

    `def spider_closed(self, spider):`
        `self.exporter.finish_exporting()`
        `file = self.files.pop(spider)`
        `file.close()`

    `def process_item(self, item, spider):`
        `self.exporter.export_item(item)`
        `return item`

Esta es una plantilla donde para cada spider se ha de rellenar los campos en el metodo spider_opened

   `def spider_opened(self, spider):`
        `file = open('%s_items.csv' % spider.name, 'w+b')`
        `self.files[spider] = file`
        `self.exporter = CsvItemExporter(file)`
        `self.exporter.fields_to_export = [**'titulo' , 'tituloOriginal' , 'anyo' , 'pais' , 'duraccion' , 'presupuesto' , `**
        **`'genero' , 'estudio' , 'distribuidora' , 'ranking' , 'listas'**]`
        `self.exporter.start_exporting()`

Para que esto funcione se ha de poner en el archivo settings la etiqueta de la regla

`ITEM_PIPELINES = {`
    `'cartelera.pipelines.CarteleraPipeline': 300,`
`}`

