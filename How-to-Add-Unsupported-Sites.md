## Site Config Rules

In config files, what confuses is the related configuration of target site, so I’ll use the config example of HDHome to explain detailed config rules. The following principles need to be obeyed in site config.

* Yaml config files should be placed in `src/config` folder.Filename of config file should be the unique and common abbreviation of the new site.

* The site data will be formed into a unified format after being extracted. Video attributes are divided into `category`, `videoType`, `videoCodec`, `audioCodec`, `source` and `resolution`.

* On upload page, only `Category` selection is with multiple video attributes by default. `Category` part in Chinese sites is often a mix of video category and several other video attributes. The `Movie Remux` composed of category and videotype is an example. Generally, other attributes have definite meanings and can be directly matched with attributes defined in formed data. But there are special cases when category can be directly matched, though `VideoType` is still in multiple attributes, like in BHD. In this, the values of `Category` and `VideoType` should be swapped and filtering after this relies on category by default. 

* By filtering with category and other attributes, you can get the unique value of type on upload page and assign value in the drop-down select element. So even if other attributes can be directly matched, the corresponding values of category should be added together with the own values of attributes, in order to filter out the unique value with category. On the upload form of HDH, for example, the option value corresponding to `2160P` is `1`. You need to set it as the initial digit in its array (IMPORTANT). The values of `Movies UHD Blu-ray` and `Movies 2160p` in type also needs to be set as the last few digits in the array, for the video resolution of these two types is 2160P. Similarly, other attributes should be config accordingly, until the unique type can be derived from the intersecting.

* If some of the attributes in standard data have no corresponding form to be filled into in a site, the attribute of `selector` key is no longer needed. You only need to config the `map` key, following the rule above. 

* In different sites, attributes subordinated to map of different attributes may have additions or reductions. For example, in BHD, bluray is further divided into BD100, BD66, BD50, etc. In this case, just add these items into map. Corresponding processing needs to be done when handling target data in these sites.

* Tags needs to be checked in some Chinese sites. For now, only tags of `Mandarin`, `Chinese`, `Cantonese`, `HDR10`, `HDR10`+, `DolbyVision`, `DIY` are supported. Config the tag attribute with the corresponding CSS selector will do.

* Corresponding quick search config needs to be added for a new site. See the example of config.

## Config YAML example

```
 HDHome:
    url: 'https://hdhome.org'
    host: hdhome.org
    siteType: NexusPHP
    asSource: false
    asTarget: true
    uploadPath: /upload.php
    # quick search related config
    search:
      # search path
      path: /browse.php
      # option value of imdb search select element
      imdbOptionKey: '4'
      # option value of movie name search select element
      nameOptionKey: '0'
      # imdb replacer
      replaceKey: ['tt','imdb']
      # params for search default ordered in torrent size
      params:
        # key with search parm
        search: '{imdb}'
        # if imdb search key differs from the name search key，an independent search key is needed
        search: '{name}'
        sort: '5'
        type: desc
        # search type 
        search_area: '{optionKey}'
    # name or title
    name: 
      # dom selector of corresponding input or select element
      selector: '#name'  
    subtitle:
      selector: 'input[name="small_descr"]'
    description:
      selector: '#descr'
    imdb:
      selector: 'input[name="url"][type="text"]'
    # douban link, leave empty if not support 
    douban:
      selector: 'input[name="douban_id"]'
    # anonymous upload
    anonymous: 
      selector: 'input[name="uplver"]'
    # tag checkbox
    tags: 
      chineseAudio: '#tag_gy'
      DIY: '#tag_diy'
      cantoneseAudio: '#tag_yy'
      chineseSubtitle: '#tag_zz'
      HDR: '#tag_hdr10'
      HDR10+: '#tag_hdrm'
      DolbyVision: '#tag_db'
     # like movie,tv,tvPack, etc. 
    category: 
      selector: '#browsecat'
      map:
        movie:
          - '411'
          - '412'
        tv:
          - '425'
          - '426'
        tvPack:
          - '432'
          - '433'
        documentary:
          - '417'
          - '418'
        concert: '441'
        sport:
          - '442'
          - '443'
        cartoon:
          - '444'
          - '445'
        variety: []  
    videoCodec:
      selector: 'select[name="codec_sel"]'
      map:
        h264: '1'
        hevc: '12'
        x264: '1'
        x265: '2'
        h265: '2'
        mpeg2: '4'
        mpeg4:
          - '5'
          - '412'
          - '418'
          - '426'
          - '433'
          - '445'
        vc1: '3'
        xvid: '5'
        dvd: '5'    
    source:
      selector: 'select[name="source_sel"]'
      map:
        uhdbluray: '9'
        bluray: '1'
        hdtv: '4'
        dvd: '3'
        web: '7'
        vhs: '8'
        hddvd: '8'    
    audioCodec:
      selector: 'select[name="audiocodec_sel"]'
      map:
        aac: '6'
        ac3: '15'
        dd: '15'
        dd+: '15'
        dts: '3'
        truehd: '13'
        lpcm: '14'
        dtshdma: '11'
        atmos: '12'
        dtsx: '17'
    videoType:
      selector: 'select[name="medium_sel"]'
      map:
        uhdbluray:
          - '10'
          - '499'
        bluray:
          - '1'
          - '450'
        remux:
          - '3'
          - '415'
        encode:
          - '7'
          - '411'
        web:
          - '11'
          - '411'
        hdtv:
          - '5'
          - '412'
          - '413'
        dvd:
          - ''
          - '411'
        dvdrip:
          - '7'
          - '411'
        other: ''  
    resolution:
      selector: 'select[name="standard_sel"]'
      map:
        2160p:
          - '1'
          - '499'
          - '416'
        1080p:
          - '2'
          - '414'
        1080i:
          - '3'
          - '424'
        720p:
          - '4'
          - '413'
        576p:
          - '5'
          - '411'
        480p:
          - '5'
          - '411'
```