# Default YAML files

There's a set of attributes that mark textual contents.

## ```title```, ```label``` and ```fixed```:

Those attributes are plain text and can have HTML markup (such as <br/>, <b></b>, <i></i>).

```
title: "Produto Interno Bruto - PIB (por Mil Reais)"
```

```fixed``` can be found nested in a ```content``` attribute.

```yaml
content:
        fixed: "O produto interno bruto (PIB) representa a soma de todos os bens e serviços finais produzidos numa determinada região durante um período determinado. É um dos indicadores mais utilizados para quantificar a atividade econômica de uma região."
```

## ```template``` (under ```content```):

A template is a text content (therefore, nested in a ```content``` attribute) that holds numbered placeholders ({0}, {1} ... {n}) for values defined in the ```args``` sibling section (fetched via ajax calls or internal front-end observers).

```yaml
content:
        template: "Em {0}, o PIB do município era de {1}, e participava com {2} do PIB de sua unidade federativa. Diante da concentração de boa parte do PIB em um número pequeno de municípios é importante estar atento ao ordenamento do valor do PIB municipal dentro da unidade federativa e do país e também da posição em relação à média do PIB municipal da unidade federativa e do país. Os gráficos demonstram qual é posição do PIB municipal em relação ao estado e o país e também em relação à média do estado e do país."
        preloaded:
          prop: "indicadores"
          function: "slice"
          id: "01_16_01_00"
          competencia: "2015"
        args:
          - named_prop: 'nu_competencia'
            format: 'inteiro'
            casasDecimais: 0
          - named_prop: 'vl_indicador'
            format: 'monetario'
          - named_prop: 'pct_uf'
            format: 'porcentagem'
            casasDecimais: 1
```

# Template YAML files

Some YAML files are partially filled by the datahub-api. Such cases require extra attention, for all content attributes before-mentioned may hold a different kind of interpolation (without number - {}). They can be moved inside the content, but its number must be kept during translation.

```
```