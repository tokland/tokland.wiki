# Introducción #

La consulta del Diccionario de la Real Academia Española a través de su [página web](http://lema.rae.es/drae//) es libre, pero este servicio no es siempre suficiente; en primer lugar porque te obliga a estar conectado a Internet, y en segundo porque disponer de los datos en bruto (en forma de ficheros, base de datos o lo que sea) posibilitan análisis automatizados que de otra forma son imposibles.

En este documento se hace un repaso de los scripts (bajo licencia GPL) necesarios para generar el diccionario localmente. Echa un vistazo al repositorio para ver cómo generar otros formatos (dictd, SQL).

# Descarga #

https://github.com/tokland/tokland/releases

# Instalación #

Instrucciones para sistemas operativos UNIX:

```
$ wget https://github.com/tokland/tokland/releases/download/1.0/drae-dict-201205-2.tar.gz
$ tar xvzf drae-dictd-2012_05.tgz
$ sudo cp drae.index drae.dict.dz /usr/share/dictd/
$ sudo dictdconfig --write # Necesario en algunas distros (Debian/Ubuntu)
$ sudo /etc/init.d/dictd restart # sudo /etc/rc.d/dictd restart 
```

# Fuentes #

El código (requisitios: _bash_/_ruby_) está en el repositorio:

```
$ git clone https://github.com/tokland/tokland/
$ wget http://dirae.es/static/lemario-20110414.txt
$ bash download_from_words_list.sh lemario-20110414.txt html
$ bash generate.sh html drae
```