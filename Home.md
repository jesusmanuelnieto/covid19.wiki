<p>Aprovechando los recientes acontecimientos ocurridos a nivel mundial, se presta una muy buena oportunidad de poder realizar un análisis de datos a aquellas personas que comenzamos a dar nuestros primeros pasos en este apasionante mundo de la estadística.&nbsp;</p>
<p> Para la visualización de datos, he creado unas vistas, en mi web personal desde las cuales poder descargar tanto datos, como gráficas, en la dirección <a href="https://etani.es/index.php/analisis-de-datos">https://etani.es/index.php/analisis-de-datos</a>


<p>La motivación viene dada por la posibilidad&nbsp; de poder generar visualizaciones y modelos, en base a un acontecimiento que por desgracia, en este momento está "vivo", cada día se van sumando datos y más datos, que nos obligan a revisar los modelos realizados. Poder visualizar los mismos y hacernos preguntas, generar hipótesis de trabajo, y poder aceptar o rechazar las mismas, a través de:</p>
<ul>
	<li>Las noticias diarias en medios de comunicación.</li>
	<li>Artículos científicos.</li>
	<li>Redes sociales donde profesionales sanitarios, virólogos, epidemiólogos, nos indican de que forma miden ellos el avance del virus.&nbsp;</li>
	<li>La Organización mundial de la salud, O.M.S.&nbsp;<a href="https://www.who.int/es">https://www.who.int/es</a></li>
	<li>Redes sociales de analistas de datos como&nbsp;<a href="https://www.kaggle.com/">https://www.kaggle.com</a></li>
	<li>O incluso las experiencias aportadas a través de amigos, familiares que trabajan en "primera línea de fuego", como policías, médicos, enfermeros, cajeros, reponedores, o transportistas ...&nbsp;</li>
</ul>

<p align="center"><img style="vertical-align: middle; display: block; margin-left: auto; margin-right: auto;" src="https://etani.es/images/lenguajes/tidyverse.jpeg" alt="tidyverse" width="351" height="250" />
</p>
<p>Antes de continuar, indicar que este estudio lo realizo en condición de ingeniero informático, experto en desarrollo de soluciones fullstack, por este motivo, me he centrado en la adquisición, limpieza, de datos, dejando y exportando un data frame cuadrado donde por cada línea tendremos una observación y por cada columna, una variable.&nbsp;</p>
<p>He calculado algunas variables, que se comentarán en el detallado del estudio, con una breve explicación del motivo de la misma. Por tanto, en ningún caso pretende ser un estudio que tenga validez alguna más allá de un entrenamiento en mis estudios sobre análisis de datos.&nbsp;&nbsp;</p>
<p>Como nota final, indicar que, se hace un detallado de Castilla y León y Salamanca, dado que es la ciudad donde vivo.&nbsp;</p>
<p>Para el análisis he utilizado la siguiente infraestructura técnica:&nbsp;</p>
<ul>
	<li>Leguaje <strong>R</strong> y <strong>Rstudio</strong> como entorno de desarrollo, con los siguientes paquetes:
		<ul>
			<li><strong>Tidyverse</strong><a href="https://www.tidyverse.org/">https://www.tidyverse.org/</a>, haciendo uso de los paquetes contenidos:
				<ul>
					<li>Para hacer la limpieza y transformaciones de datos, los paquetes <strong><span style="color: #000000;">dplyr</span></strong> y <strong><span style="color: #000000;">tidyr</span></strong>
					</li>
					<li>Representaciones gráficas el paquete <strong>ggplot2</strong>.</li>
					<li>Para la persistencia de datasets y dataframes, los datos <strong>tibble</strong>.</li>
					<li>Para importación y exportación de datos en formato <strong>csv</strong> el paquete <strong>readr</strong>
					</li>
					<li>Para la transformación de fechas, paquete <strong>lubridate</strong>
					</li>
					<li>Para el trabajo con cadenas de texto, el paquete <strong>stringr</strong>
					</li>
					<li>Trabajo con modelos lineales, modelos de regresión paquete <strong>modelr</strong>.</li>
				</ul>
			</li>
		</ul></li>
	<li>Sistemas operativo <strong>Ubuntu Desktop 19.10</strong></li>
	<li>Un ordenador portátil <strong>hp elitebook 820 G3</strong> con su tarjeta gráfica <strong>intel HD integrada</strong>, <strong>20 GB de RAM DDR4</strong>, <strong>procesador intel i5 6ª generación</strong>, y <strong>disco duro de 540 GB SSD</strong>.&nbsp;</li>
	<li>Repositorio del proyecto público, ubicado en github:&nbsp;<a href="https://github.com/jesusmanuelnieto/covid19">https://github.com/jesusmanuelnieto/covid19</a>
		<ul>
			<li>Dataset de entrada en carpeta /data/csv</li>
			<li>Dataframe de salida en carpeta /data/csv</li>
			<li>Gráficas generadas por los scripts R en carpeta /data/png</li>
			<li>Código fuente ubicado en los scripts R, en la carpeta raíz</li>
		</ul></li>
	<li>Fuentes de datos:
		<ul>
			<li>Datos globales <strong>github.com</strong>:&nbsp;&nbsp;<a href="https://github.com/datasets/covid-19">https://github.com/datasets/covid-19</a>
			</li>
			<li>Datos nacionales, <strong>Ministerio de Sanidad Reino de España</strong>:&nbsp;<a href="https://covid19.isciii.es/">https://covid19.isciii.es/</a>
			</li>
			<li>Datos de Castilla y León, portal estadístico de la <strong>Junta de Castilla y león</strong>:&nbsp;<a href="https://analisis.datosabiertos.jcyl.es/pages/coronavirus/">https://analisis.datosabiertos.jcyl.es/pages/coronavirus/</a>
			</li>
		</ul></li>
</ul>