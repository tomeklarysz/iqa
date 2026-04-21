### JOD:
- 0.0 oznacza, że zdjęcie jest identyczne z oryginałem (brak zauważalnych różnic).

- Im niższa liczba, tym gorsza jakość (więcej błędów widocznych dla człowieka).

- Różnica 1 punktu JOD między dwoma obrazami oznacza, że 75% obserwatorów uzna obraz z wyższym wynikiem za lepszy.

## Obraz referencyjny:
![reference](images\zdjecie_testowe.jpg)


### Szum cyfrowy 

- FovVideoVDP: 4.3962 [JOD]

![szum cyfrowy](images\szum_cyfrowy.jpg)

#### Heatmap

| FovVideoVDP | ColorVideoVDP |
|---|---|
| ![heatmap szum cyfrowy](images/szum_cyfrowy_heatmap.png) | ![heatmap szum cyfrowy color](images/szum_cyfrowy_heatmap_color.png) |

- ColorVideoVDP: 5.1136 [JOD]


### Niska rozdzielczość 

- FovVideoVDP: 7.5401 [JOD]

![reference](images\niska_rozdzielczosc.jpg)

#### Heatmap

| FovVideoVDP | ColorVideoVDP |
|---|---|
| ![heatmap niska rozdzielczość](images/niska_rozdzielczosc_heatmap.png) | ![heatmap niska rozdzielczosc color](images/niska_rozdzielczosc_heatmap_color.png) |

- ColorVideoVDP: 7.4485 [JOD]

### Niedoświetlone 

- FovVideoVDP: 6.0818 [JOD]

![reference](images\niedoswietlone.jpg)

#### Heatmap

| FovVideoVDP | ColorVideoVDP |
|---|---|
| ![heatmap niedoświetlone](images/niedoswietlone_heatmap.png) | ![heatmap niedoswietlone color](images/niedoswietlone_heatmap_color.png) |

- ColorVideoVDP: 9.0980 [JOD]

### Rozmycie Gaussa 

- FovVideoVDP: 7.7095 [JOD]

![reference](images\rozmycie_gauss.jpg)

#### Heatmap

| FovVideoVDP | ColorVideoVDP |
|---|---|
| ![heatmap rozmycie gaussa](images/rozmycie_gauss_heatmap.png) | ![heatmap rozmycie gauss color](images/rozmycie_gauss_heatmap_color.png) |

- ColorVideoVDP: 7.0322 [JOD]

### Kompresja q30 

- FovVideoVDP: 9.2954 [JOD]

![reference](images\kompresja_q30.jpg)

#### Heatmap

| FovVideoVDP | ColorVideoVDP |
|---|---|
| ![heatmap kompresja q30](images/kompresja_q30_heatmap.png) | ![heatmap kompresja q30 color](images/kompresja_q30_heatmap_color.png) |

- ColorVideoVDP: 9.0340 [JOD]

### Kompresja q10 

- FovVideoVDP: 8.0004 [JOD]

![reference](images\kompresja_q10.jpg)

#### Heatmap

| FovVideoVDP | ColorVideoVDP |
|---|---|
| ![heatmap kompresja q10](images/kompresja_q10_heatmap.png) | ![heatmap kompresja q10 color](images/kompresja_q10_heatmap_color.png) |

- ColorVideoVDP: 8.1087 [JOD]

Obraz testowy: szum_cyfrowy.jpg, Wynik FovVideoVDP: 4.3962 [JOD]
Obraz testowy: niska_rozdzielczosc.jpg, Wynik FovVideoVDP: 7.5401 [JOD]
Obraz testowy: niedoswietlone.jpg, Wynik FovVideoVDP: 6.0818 [JOD]
Obraz testowy: rozmycie_gauss.jpg, Wynik FovVideoVDP: 7.7095 [JOD]
Obraz testowy: kompresja_q30.jpg, Wynik FovVideoVDP: 9.2954 [JOD]
Obraz testowy: kompresja_q10.jpg, Wynik FovVideoVDP: 8.0004 [JOD]


Obraz testowy: szum_cyfrowy.jpg, Wynik Color VideoVDP: 5.1136 [JOD]
Obraz testowy: niska_rozdzielczosc.jpg, Wynik Color VideoVDP: 7.4485 [JOD]
Obraz testowy: niedoswietlone.jpg, Wynik Color VideoVDP: 9.0980 [JOD]
Obraz testowy: rozmycie_gauss.jpg, Wynik Color VideoVDP: 7.0322 [JOD]
Obraz testowy: kompresja_q30.jpg, Wynik Color VideoVDP: 9.0340 [JOD]
Obraz testowy: kompresja_q10.jpg, Wynik Color VideoVDP: 8.1087 [JOD]