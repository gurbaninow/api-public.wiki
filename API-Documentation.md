This is Documentation for the current production API, located at [api.gurbaninow.com/v2](https://api.gurbaninow.com/v2).

1. [Metadata](#metadata)
	* [Sources](#sources)
	* [Writers](#writers)
2. [Search](#search)
3. [Shabad](#shabad)
	* [Random Shabad](#random-shabad)
4. [Banis](#banis)
	* [Retrieve Bani](#retrieve-bani)
5. [Hukamnama from Sri Darbar Sahib](#hukamnama-from-sri-darbar-sahib)
	* [Today](#today)
	* [Archives](#archives)
6. [Page](#page)
7. [Line](#line)
8. [GurbaniAkhar/Unicode Converter](#gurbaniakharunicode-converter)


## Metadata

The API provides endpoints to get a list of sources and writers.

### Sources

**URL**: `https://api.gurbaninow.com/v2/meta/sources`

Returns a JSON list of sources, with the `id` and subsections for each source.

### Writers

**URL**: `https://api.gurbaninow.com/v2/meta/writers`

Returns a JSON list of writers, with the `id` and name for each writer.

## Search

**URL**: `https://api.gurbaninow.com/v2/search/:query`  
**Example**: `https://api.gurbaninow.com/v2/search/DDrgj/?source=1&searchtype=1`


Variable|Purpose
:--|:--
`:query`    |The Actual Query, whatever is typed into the Search Box.<br> **INFO:** GurbaniAkhar Keyset and Unicode can be used for searching on `searchtype`: `0` and `1`. `searchtype`: `2` only supports GurbaniAkhar. **URL Encoding is Recommended**
`source`    | Sets which Source you want Shabads from.<br> **Default is All Sources**, Use Source ID from the [Sources metadata endpoint](#sources).
`searchtype`| Search Type<br> `0` - First Letter Start (Gurmukhi) **(DEFAULT)**<br> `1` - First Letter Anywhere (Gurmukhi)<br> `2` - Full Word/Line (Gurmukhi)<br><!-- `3` - Full Word/Line (English)<br>--> `4` - Search All Words (Gurmukhi)<br><!-- `5` - Search All Words (English)<br>--> `6` - Search Any Words (Gurmukhi)<br><!-- `7` - Search Any Words (English)-->
`writer`    | Set Writer<br> **Default is All Writers**, Use Writer ID from the [Writer metadata endpoint](#writers).
`raag`      | Set Subsection<br> **Default is All Raags**, Use Source ID from the [Sources metadata endpoint](#sources).
`ang`       | Ang/PageNo<br>Leave Empty if Not Used<br> `1,2,3,4,....` - Specify Ang/PageNo
`results`| Set Count of Results **(DEFAULT 20, MAX 100)** <br /> In case skip is set, this will return results from the `skip` to `skip+results` results.
`skip`| Skip Records **(DEFAULT 0)** <br /> For example, if you want 20 to 30 results, set skip=20 and results=10

## Shabad

**URL**: `https://api.gurbaninow.com/v2/shabad/:id`  
**Example**: `https://api.gurbaninow.com/v2/shabad/02L`

Variable|Purpose
:--|:--
`:id`|ShabadID

### Random Shabad

**URL**: `https://api.gurbaninow.com/v2/shabad/random`

Redirects to a Random Shabad

## Banis

**URL**: `https://api.gurbaninow.com/v2/banis`

Returns a JSON list of banis, with the `id` and name for each bani.

### Retrieve Bani

**URL**: `https://api.gurbaninow.com/v2/banis/:id`  
**Example**: `https://api.gurbaninow.com/v2/banis/1`

Variable|Purpose
:--|:--
`:id`|Bani ID

## Hukamnama from Sri Darbar Sahib

### Today

**URL**: `https://api.gurbaninow.com/v2/hukamnama/today`

Returns Hukamnama from Sri Darbar Sahib. It fetches from SikhNet.com.

### Archives

**URL**: `https://api.gurbaninow.com/v2/hukamnama/:year/:month/:day`

**Example**: `https://api.gurbaninow.com/v2/hukamnama/2017/1/1`

#### NOTE: Hukamnama Archives only go back up to Year 2002.

## Page

**URL**: `https://api.gurbaninow.com/v2/ang/:page`  

**Examples**: `https://api.gurbaninow.com/v2/ang/917`, `https://api.gurbaninow.com/v2/ang/1?source=2`   

Variable|Purpose
:--|:--
`:page`   | Page Number from Source.
`:source`| Sets which Source you want Page from.<br> **DEFAULT is `1`** (Sri Guru Granth Sahib Ji)<br> Use Source ID from the [Sources metadata endpoint](#sources).

## Line

**URL**: `https://api.gurbaninow.com/v2/line/:id`  
**Example**: `https://api.gurbaninow.com/v2/line/YLSG`

Variable|Purpose
:--|:--
`:id`|Line ID

## GurbaniAkhar/Unicode Converter

**URL**: `https://api.gurbaninow.com/v2/convert/:type/:text`

#### NOTE: Deprecated Endpoint, use the [gurmukhi-utils](https://www.npmjs.com/package/gurmukhi-utils) npm module instead. 

Variable|Purpose
:--|:--
`:type`|`unicode` - GurbaniAkhar to Unicode<br> `akhar` - Unicode to GurbaniAkhar
`:text`|Text to be Converted. **URL Encoding is Recommended**
