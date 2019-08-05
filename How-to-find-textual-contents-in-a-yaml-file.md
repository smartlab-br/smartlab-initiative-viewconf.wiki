# Default YAML files

There's a set of attributes that mark textual contents.

## ```title```, ```label``` and ```fixed```:

Those attributes are plain text and can have HTML markup (such as ```<br/>```, ```<b></b>```, ```<i></i>```).

```yaml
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

# Template YAML files (inside ```cards``` folder)

Some YAML files are partially filled by the datahub-api. Such cases require extra attention, for all content attributes before-mentioned may hold a different kind of interpolation (without number - {}). They can be moved inside the content, but its number must be kept during translation.

```yaml
content:
      template: "Em destaque, a situação da UF em relação aos municípios de seu âmbito nos quais se apurou haver {}. No mapa, comparam-se distintos municípios quanto à existência dessa ação do poder público. A escala vai do branco (menor percentual) para o azul (maior percentual de municípios na UF)."
```

If you need to change the order of the parameters, refer to the sibling ```args``` attribute. By changing their order, the interpolation will automatically build the text based on the new positions. All API interpolation should be identifiable by the presence of a ```base_object```, declared in the leading ```api_obj_collection```, under the ```instances``` attribute. If there are numbered placeholders (```{n}```) and args without a ```base_object```, there's a double interpolation going on.

## Double interpolation

You might find exceptional cases where the same content holds the two kinds of interpolations - ```{}``` and ```{n}```. In such situations, the datahub-api will run an interpolation (replacing ```{}```) and then leave the rest of the assertion (```{n}``` placeholders) to the front-end for a number of reasons.

# Additional hints for YAML editing

## Character escaping

Whenever you need to use double quotes INSIDE a content, use a ```\"```, otherwise the YAML won't work. If you're using single quotation to enclose all the content, the escaping ```\``` should be placed when a single quote is needed INSIDE the text

## Breaking lines

Sometimes the text is too long to be edited in a single line. In those cases, just break the line and keep the indentation of the text consistent (under the first letter of the content). As long as there's only one opening and one closing ```"```, the YAML reading should be fine.