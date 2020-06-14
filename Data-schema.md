The end goal of CampaignGenerator is to generate campaign data to allow downstream to process. Currently there are six fields in each campaign data:

``` TypeScript
{
    name: string,
    content: map,
    schedule: map,
    demographic: map,
    start: time,
    timestamp: time,
    // TODO: translations
}
```

### name
`string` type contains the name of the campaign. For example, "Get 50% discounts on these products".

### content
`map`/`object` type contains the content of the campaign. It is in [Delta](https://quilljs.com/docs/delta/) format. For example:

``` TypeScript
{
  ops: [
    { insert: 'Gandalf', attributes: { bold: true } },
    { insert: ' the ' },
    { insert: 'Grey', attributes: { color: '#cccccc' } }
  ]
}
```

### schedule
`map`/`object` type contains the schedule for the campaign to be sent. The schema for the type is follow:

``` TypeScript
{
    type: string, // 'onetime' or 'recurring'
    dateStart: map = {
        year: number,
        month: number,
        day: number
    },
    dateEnd: map = {
        year: number,
        month: number,
        day: number
    },
    time: map = {
        hour: number,
        minute: number,
        second: number
    },
    repeat: string, // 'day', 'week', 'month', or 'year',
    weekDays: Array, // [1~7] (i.e. monday~sunday)
    monthDay: map = {
        day: number,
        number: number
    },
    yearDay: map = {
        month: number,
        day: number,
        number: number
    }
}
```

**type**: indicates the campaign is onetime or recurring.

**dateStart**: indicates the start date of the campaign.

**dateEnd**: indicates the end date of the campaign.

**time**: indicates when to send the campaign on a day.

**repeat**: indicates how frequent to send the campaign. Daily, weekly, monthly, or yearly.

**weekDays**: if the `repeat` is `week` then this indicates a list of days in a week to send the campaign.

**monthDay**: if the `repeat` is `month` and `number` and `day` fields are not `null` then this indicates the campaign repeats every month on the `number` (e.g. 1 = first, 2 = second) of `day` (e.g. 1 = Monday, 2 = Tuesday), otherwise the campaign repeats monthly on each month day from the `dateStart` field.

**yearDay**: if the `repeat` is `year` and `number` and `day` and `month` fields are not `null` then this indicates the campaign repeats every year on the `number` (e.g. 1 = first, 2 = second) of `day` (e.g. 1 = Monday, 2 = Tuesday) in `month` (e.g. 1 = January, 2 = February), otherwise the campaign repeats yearly on each date from the `dateStart` field.

**Note**: the `monthDay` and `yearDay` fields might be redundant as it can simply be a `boolean` field to indicates it is an exact date or the number of week then infer the date from `dateStart` field. But it works is all it matters, plus redundancy make sure correctness.

### demographic

`map`/`object` type contains the demographic for the campaign to be sent. The schema for the type is follow:

``` TypeScript
{
    gender: string, // 'male', 'female', or 'neutral'
    minAge: number,
    maxAge: number,
    countries: Array
}
```

**gender**: indicates the gender the campaign is targeting. One of `male`, 'female`, or `neutral`.

**minAge**: indicates the target users' minimal age.

**maxAge**: indicates the target users' maximal age. If can be same as `minAge`, but cannot be smaller than `minAge`.

**countries**: indicates list of countries the campaign is going to send. The complete list is in [constant.ts](https://github.com/Liang-Hsuan/CampaignGenerator/blob/master/src/app/constants.ts).

### start

`time` type, alias to `schedule.dateStart` + `schedule.time`. Convenience metadata for sorting purpose.

### timestamp

`time` type indicates the time when the campaign is generated. Convenience metadata for sorting purpose.

## Complete examples

Now we can look at the actual data from the [examples](Examples) page.

<details>
<summary>Click to see example 1 data</summary>

``` JSON
{
    "name":"Fido Newsletter",
    "content":{
        "ops":[
            {
                "insert":{
                    "image":"https://blog.paytm.ca/wp-content/uploads/2016/03/Fido-logo-4-1-1-1.png"},
                    "attributes":{
                        "style":"display: block; margin: auto;",
                        "width":"209"
                    }
            },{
                "attributes":{
                    "spacing":"1.5"
                },
                "insert":"\\n\\n"
            },{
                "attributes":{
                    "bold":true,
                    "size":"22px"
                },
                "insert":"FRIENDS AND FAMILY FIRST"
            },{
                "insert":"\\n",
                "attributes":{
                    "align":"center",
                    "spacing":"36px"
                }
            },{
                "attributes":{
                    "bold":true
                },
                "insert":"SAVE UP TO $160 ON A NEW LINE AND GET THE SLEEK IPHONE XR"
            },{
                "attributes":{
                    "align":"center",
                    "spacing":"18px"
                },
                "insert":"\\n\\n"
            },{
                "attributes":{
                    "bold":true,
                    "size":"22px",
                    "color":"#000000",
                    "style":"border-width: initial; border-color: initial; border-image: initial; max-width: 100%; display: block; margin: auto;",
                    "link":"http://mobile.fido.ca/a/hBe4ngrB74XVuB92DSwNs0inOUO/hero"
                },
                "insert":{
                    "image":"http://f.mobile.fido.ca/i/13/2078373230/F202048_061020_Image_CBM_AAL_June_iPhoneXr_640x640_E.jpg"
                }
            },{
                "insert":"\\n"
            },{
                "attributes":{
                    "spacing":"18px"
                },
                "insert":"\\n"
            },{
                "insert":" SAVE UP TO $160 ",
                "attributes":{
                    "padding":"0.75em 0px",
                    "color":"#000000",
                    "size":"22px",
                    "bold":true,
                    "background":"#ffe600"
                }
            },{
                "insert":"\\n",
                "attributes":{
                    "align":"center",
                    "spacing":"1.5",
                    "header":2
                }
            },{
                "insert":"    on a new line   ",
                "attributes":{
                    "color":"#000000",
                    "background":"#ffe600",
                    "padding":"0.75em 0px"
                }
            },{
                "attributes":{
                    "spacing":"1.5",
                    "align":"center"
                },
                "insert":"\\n"
            },{
                "insert":"\\n",
                "attributes":{
                    "header":1,
                    "align":"center"
                }
            }
        ]
    },
    "demographic": {
        "maxAge":100,
        "minAge":0,
        "gender":"neutral",
        "countries":["CA"]
    },
    "schedule":{
        "type":"onetime",
        "time":{
            "minute":0,
            "hour":15,
            "second":0
        },
        "repeat":null,
        "dateStart":{
            "day":30,
            "month":6,
            "year":2020
        },
        "monthDay":null,
        "weekDays":null,
        "dateEnd":null,
        "yearDay":null
    }
}
```
</details>

<details>
<summary>Click to see example 2 data</summary>

``` JSON
{
    "name":"Wish Campaign",
    "content":{
       "ops":[
          {
             "insert":{
                "image":"https://upload.wikimedia.org/wikipedia/commons/thumb/3/31/Wish_logo.svg/1200px-Wish_logo.svg.png"
             },
             "attributes":{
                "style":"display: block; margin: auto;",
                "width":"221"
             }
          },
          {
             "insert":"\\n"
          },
          {
             "attributes":{
                "align":"center"
             },
             "insert":"\\n"
          },
          {
             "attributes":{
                "link":"WOMEN",
                "color":"#444444"
             },
             "insert":"WOMEN"
          },
          {
             "insert":"  ",
             "attributes":{
                "color":"#888888"
             }
          },
          {
             "attributes":{
                "color":"#444444"
             },
             "insert":" "
          },
          {
             "insert":"MEN",
             "attributes":{
                "color":"#444444",
                "link":"MEN"
             }
          },
          {
             "insert":"   ",
             "attributes":{
                "color":"#444444"
             }
          },
          {
             "insert":"ACCESSORIES",
             "attributes":{
                "link":"ACCESSORIES",
                "color":"#444444"
             }
          },
          {
             "insert":"   ",
             "attributes":{
                "color":"#444444"
             }
          },
          {
             "attributes":{
                "color":"#444444",
                "link":"HOME"
             },
             "insert":"HOME"
          },
          {
             "attributes":{
                "color":"#444444"
             },
             "insert":"   "
          },
          {
             "insert":"DECOR",
             "attributes":{
                "link":"DECOR",
                "color":"#444444"
             }
          },
          {
             "insert":"   ",
             "attributes":{
                "color":"#444444"
             }
          },
          {
             "insert":"GADGETS",
             "attributes":{
                "color":"#444444",
                "link":"GADGETS"
             }
          },
          {
             "insert":"\\n\\n",
             "attributes":{
                "align":"center"
             }
          },
          {
             "insert":"         Refer friends, earn up to $100. Share your code!         ",
             "attributes":{
                "background":"#4acfff",
                "padding":"1.25em 0px",
                "bold":true,
                "color":"#ffffff",
                "size":"14px"
             }
          },
          {
             "attributes":{
                "align":"center",
                "spacing":"2.5"
             },
             "insert":"\\n"
          },
          {
             "attributes":{
                "align":"center",
                "spacing":"1"
             },
             "insert":"\\n\\n"
          },
          {
             "insert":"Today's Trending Products",
             "attributes":{
                "color":"#4acfff",
                "italic":true,
                "size":"18px"
             }
          },
          {
             "insert":"\\n",
             "attributes":{
                "align":"center",
                "header":1,
                "spacing":"1"
             }
          },
          {
             "attributes":{
                "align":"center",
                "spacing":"1"
             },
             "insert":"\\n"
          },
          {
             "insert":{
                "image":"https://contestimg.wish.com/api/image/fetch?contest_id=5bc01114870f8f375de8ba21&w=440&h=440&m=2"
             },
             "attributes":{
                "style":"height: 220px; width: 220px; display: block; margin: auto;",
                "width":"220",
                "alt":"Eyewear Protection W...",
                "color":"#000000",
                "height":"220",
                "link":"http://www.wish.com/home?utm_campaign=5ee22ada1108635b575da030&uuid=daa5f55f5ff34a838da3327e3e93fe60&cmpgnid=5ee22ada1108635b575da030&ee=v1_3GARStHQrkcdLppAXVRJt7XJ1jEhHKdQMkEjyY8XbXuU87yLPRoKkPKHeF3quYRW3vLpUn8tyhjNtUaW2gFp&email_section=core_cids_0&rerank=5bc01114870f8f375de8ba21&exzpl=ctp-1&filter=xparam-5ee22de51108635b575da031&utm_medium=email&utm_source=Wish+Discount&recvuid=5a0e4841b09c042d1ea25f3b&iscommerc=1"
             }
          },
          {
             "insert":"\\n"
          },
          {
             "attributes":{
                "size":"16px",
                "bold":true,
                "color":"#2fb7ec"
             },
             "insert":"$8"
          },
          {
             "insert":"\\n",
             "attributes":{
                "align":"center"
             }
          },
          {
             "insert":{
                "image":"https://contestimg.wish.com/api/image/fetch?contest_id=59f81787a2ef557d9aefe2b7&w=440&h=440&m=2"
             },
             "attributes":{
                "color":"#000000",
                "height":"220",
                "style":"height: 220px; width: 220px; display: block; margin: auto;",
                "alt":"Polarized UV400 Sung...",
                "width":"220",
                "link":"http://www.wish.com/home?utm_campaign=5ee22ada1108635b575da030&uuid=daa5f55f5ff34a838da3327e3e93fe60&cmpgnid=5ee22ada1108635b575da030&ee=v1_3GARStHQrkcdLppAXVRJt7XJ1jEhHKdQMkEjyY8XbXuU87yLPRoKkPKHeF3quYRW3vLpUn8tyhjNtUaW2gFp&email_section=core_cids_1&rerank=59f81787a2ef557d9aefe2b7&exzpl=ctp-1&filter=xparam-5ee22de51108635b575da031&utm_medium=email&utm_source=Wish+Discount&recvuid=5a0e4841b09c042d1ea25f3b&iscommerc=1"
             }
          },
          {
             "insert":"\\n"
          },
          {
             "insert":"$9",
             "attributes":{
                "size":"16px",
                "color":"#2fb7ec",
                "bold":true
             }
          },
          {
             "insert":"\\n",
             "attributes":{
                "align":"center"
             }
          },
          {
             "insert":"  "
          },
          {
             "attributes":{
                "height":"220",
                "style":"height: 220px; width: 220px; display: block; margin: auto;",
                "link":"http://www.wish.com/home?utm_campaign=5ee22ada1108635b575da030&uuid=daa5f55f5ff34a838da3327e3e93fe60&cmpgnid=5ee22ada1108635b575da030&ee=v1_3GARStHQrkcdLppAXVRJt7XJ1jEhHKdQMkEjyY8XbXuU87yLPRoKkPKHeF3quYRW3vLpUn8tyhjNtUaW2gFp&email_section=core_cids_2&rerank=5d3c0b66194da723d5dcc36c&exzpl=ctp-1&filter=xparam-5ee22de51108635b575da031&utm_medium=email&utm_source=Wish+Discount&recvuid=5a0e4841b09c042d1ea25f3b&iscommerc=1",
                "alt":"YM 8018 Polarized Su...",
                "width":"220",
                "color":"#000000"
             },
             "insert":{
                "image":"https://contestimg.wish.com/api/image/fetch?contest_id=5d3c0b66194da723d5dcc36c&w=440&h=440&m=2"
             }
          },
          {
             "insert":"\\n"
          },
          {
             "insert":"$11",
             "attributes":{
                "bold":true,
                "size":"16px",
                "color":"#2fb7ec"
             }
          },
          {
             "insert":"\\n",
             "attributes":{
                "align":"center"
             }
          },
          {
             "attributes":{
                "color":"#000000",
                "link":"http://www.wish.com/home?utm_campaign=5ee22ada1108635b575da030&uuid=daa5f55f5ff34a838da3327e3e93fe60&cmpgnid=5ee22ada1108635b575da030&ee=v1_3GARStHQrkcdLppAXVRJt7XJ1jEhHKdQMkEjyY8XbXuU87yLPRoKkPKHeF3quYRW3vLpUn8tyhjNtUaW2gFp&email_section=core_cids_3&rerank=5d3cf64bd3c1cd2374221964&exzpl=ctp-1&filter=xparam-5ee22de51108635b575da031&utm_medium=email&utm_source=Wish+Discount&recvuid=5a0e4841b09c042d1ea25f3b&iscommerc=1",
                "alt":"LF 18025 New Sunglas...",
                "height":"220",
                "style":"height: 220px; width: 220px; display: block; margin: auto;",
                "width":"220"
             },
             "insert":{
                "image":"https://contestimg.wish.com/api/image/fetch?contest_id=5d3cf64bd3c1cd2374221964&w=440&h=440&m=2"
             }
          },
          {
             "insert":"\\n"
          },
          {
             "attributes":{
                "size":"16px",
                "color":"#2fb7ec",
                "bold":true
             },
             "insert":"$12"
          },
          {
             "insert":"\\n",
             "attributes":{
                "align":"center"
             }
          },
          {
             "attributes":{
                "align":"center",
                "spacing":"1"
             },
             "insert":"\\n"
          }
       ]
    },
    "demographic":{
       "gender":"male",
       "countries":[
          "CA",
          "US",
          "JP",
          "GB",
          "DE",
          "FR",
          "ES",
          "KR"
       ],
       "minAge":15,
       "maxAge":80
    },
    "schedule":{
       "yearDay":{
          "day":null,
          "month":null,
          "number":null
       },
       "dateEnd":null,
       "time":{
          "minute":0,
          "second":0,
          "hour":10
       },
       "type":"recurring",
       "weekDays":null,
       "monthDay":null,
       "dateStart":{
          "month":6,
          "day":20,
          "year":2020
       },
       "repeat":"year"
    }
 }
```
</details>

<details>
<summary>Click to see example 3 data</summary>

``` JSON
{
    "name":"Quora Feed",
    "content":{
       "ops":[
          {
             "insert":{
                "image":"http://qsf.fs.quoracdn.net/-3-images.logo.WordmarkLogo_592x200_4x.png-26-76c1a82956f8c738.png"
             },
             "attributes":{
                "width":"148",
                "color":"#2b6dad",
                "style":"outline: 0px; border: 0px; width: 148px; height: 50px; display: block; margin: auto;",
                "link":"https://www.quora.com/qemail/track_click?aoid&aoty=7&aty=4&cp=0&ct=1591870139121560&et=2&id=e54e58853da244edbfdca8d1e527f1a7&request_id=1267506153509915346&source&src=1&st=1591870139121560&stories=1_fk9LbIRdau%7C1_qGz9A1k2U7F%7C1_4m8TIyinpju%7C1_bNzBe9TyKKF%7C1_dfwuB5tOcor%7C1_jffwPLbXXBP%7C1_XtX4l8mYjqH%7C1_4M0Y5K9ET7P%7C1_mYdn61ejC11%7C1_3irr3YFhWIr&ty&ty_data&uid=zGjE07LJpSZ&v=0",
                "height":"50",
                "alt":"Quora"
             }
          },
          {
             "insert":"\\n"
          },
          {
             "insert":"${user_name}",
             "attributes":{
                "size":"16px",
                "dynamic-content":{
                   "style":"border-style:dotted;border-width:1px;",
                   "key":"user_name"
                }
             }
          },
          {
             "insert":"'s Digest",
             "attributes":{
                "size":"16px"
             }
          },
          {
             "attributes":{
                "align":"center",
                "header":2
             },
             "insert":"\\n"
          },
          {
             "insert":"\\n\\nTOP STORIES FOR YOU"
          },
          {
             "insert":"\\n",
             "attributes":{
                "header":3,
                "align":"center"
             }
          },
          {
             "insert":{
                "divider":true
             }
          },
          {
             "insert":"${stories}",
             "attributes":{
                "dynamic-content":{
                   "key":"stories",
                   "style":"border-style:dotted;border-width:1px;"
                }
             }
          },
          {
             "attributes":{
                "header":3,
                "align":"center"
             },
             "insert":"\\n"
          },
          {
             "insert":"\\nFollow Quora on:"
          },
          {
             "attributes":{
                "align":"center"
             },
             "insert":"\\n"
          },
          {
             "insert":{
                "image":"http://qsf.fs.quoracdn.net/-3-images.new_grid.facebook_white_bg_2x.png-26-857db968c13adc73.png"
             },
             "attributes":{
                "color":"#2b6dad",
                "width":"32",
                "style":"outline: 0px; border: 0px; width: 32px; height: 32px; margin-right: 8px;",
                "alt":"Facebook",
                "link":"http://www.quora.com/l/S3HtZI5Fn7WO8H348KaqiSWuDuJso3lLc-xlAvClsO0k5kDhqAv1",
                "height":"32"
             }
          },
          {
             "attributes":{
                "style":"outline: 0px; border: 0px; width: 30px; height: 24px; margin-bottom: 4px;",
                "alt":"Twitter",
                "height":"24",
                "link":"http://www.quora.com/l/a~Y1He74O5Cm~QxNycRe3KKpdv-P~MDz3uAOTcompr2PZgnav1",
                "width":"30",
                "color":"#2b6dad"
             },
             "insert":{
                "image":"http://qsf.fs.quoracdn.net/-3-images.icons.twitter_bird.png-26-f514e8ff3a68b487.png"
             }
          },
          {
             "insert":"\\n",
             "attributes":{
                "align":"center"
             }
          },
          {
             "insert":"Get the App for iOS and Android"
          },
          {
             "attributes":{
                "align":"center"
             },
             "insert":"\\n"
          },
          {
             "insert":{
                "image":"http://qsf.fs.quoracdn.net/-3-images.apple_touch_icon.png-26-daab15aca98e332a.png"
             },
             "attributes":{
                "link":"http://www.quora.com/app?campaign=email_footer_links",
                "color":"#2b6dad",
                "alt":"Quora",
                "height":"32",
                "width":"32",
                "style":"outline: 0px; border: 0px; width: 32px; height: 32px; border-radius: 3px; margin-top: 8px;"
             }
          },
          {
             "attributes":{
                "align":"center"
             },
             "insert":"\\n"
          },
          {
             "insert":"\\n"
          }
       ]
    },
    "demographic":{
        "gender":"neutral",
        "maxAge":100,
        "minAge":0,
        "countries":[
           "AD",
           "AE",
           "AF",
           "AG",
           "AI",
           "AL",
           "AM",
           "AO",
           "AQ",
           "AR",
           "AS",
           "AT",
           "AU",
           "AW",
           "AX",
           "AZ",
           "BA",
           "BB",
           "BD",
           "BE",
           "BF",
           "BG",
           "BH",
           "BI",
           "BJ",
           "BL",
           "BM",
           "BN",
           "BO",
           "BQ",
           "BR",
           "BS",
           "BT",
           "BV",
           "BW",
           "BY",
           "BZ",
           "CA",
           "CC",
           "CD",
           "CF",
           "CG",
           "CH",
           "CI",
           "CK",
           "CL",
           "CM",
           "CN",
           "CO",
           "CR",
           "CU",
           "CV",
           "CW",
           "CX",
           "CY",
           "CZ",
           "DE",
           "DJ",
           "DK",
           "DM",
           "DO",
           "DZ",
           "EC",
           "EE",
           "EG",
           "EH",
           "ER",
           "ES",
           "ET",
           "FI",
           "FJ",
           "FK",
           "FM",
           "FO",
           "FR",
           "GA",
           "GB",
           "GD",
           "GE",
           "GF",
           "GG",
           "GH",
           "GI",
           "GL",
           "GM",
           "GN",
           "GP",
           "GQ",
           "GR",
           "GS",
           "GT",
           "GU",
           "GW",
           "GY",
           "HK",
           "HM",
           "HN",
           "HR",
           "HT",
           "HU",
           "ID",
           "IE",
           "IL",
           "IM",
           "IN",
           "IO",
           "IQ",
           "IR",
           "IS",
           "IT",
           "JE",
           "JM",
           "JO",
           "JP",
           "KE",
           "KG",
           "KH",
           "KI",
           "KM",
           "KN",
           "KP",
           "KR",
           "KW",
           "KY",
           "KZ",
           "LA",
           "LB",
           "LC",
           "LI",
           "LK",
           "LR",
           "LS",
           "LT",
           "LU",
           "LV",
           "LY",
           "MA",
           "MC",
           "MD",
           "ME",
           "MF",
           "MG",
           "MH",
           "MK",
           "ML",
           "MM",
           "MN",
           "MO",
           "MP",
           "MQ",
           "MR",
           "MS",
           "MT",
           "MU",
           "MV",
           "MW",
           "MX",
           "MY",
           "MZ",
           "NA",
           "NC",
           "NE",
           "NF",
           "NG",
           "NI",
           "NL",
           "NO",
           "NP",
           "NR",
           "NU",
           "NZ",
           "OM",
           "PA",
           "PE",
           "PF",
           "PG",
           "PH",
           "PK",
           "PL",
           "PM",
           "PN",
           "PR",
           "PS",
           "PT",
           "PW",
           "PY",
           "QA",
           "RE",
           "RO",
           "RS",
           "RU",
           "RW",
           "SA",
           "SB",
           "SC",
           "SD",
           "SE",
           "SG",
           "SH",
           "SI",
           "SJ",
           "SK",
           "SL",
           "SM",
           "SN",
           "SO",
           "SR",
           "SS",
           "ST",
           "SV",
           "SX",
           "SY",
           "SZ",
           "TC",
           "TD",
           "TF",
           "TG",
           "TH",
           "TJ",
           "TK",
           "TL",
           "TM",
           "TN",
           "TO",
           "TR",
           "TT",
           "TV",
           "TW",
           "TZ",
           "UA",
           "UG",
           "UM",
           "US",
           "UY",
           "UZ",
           "VA",
           "VC",
           "VE",
           "VG",
           "VI",
           "VN",
           "VU",
           "WF",
           "WS",
           "XK",
           "YE",
           "YT",
           "ZA",
           "ZM",
           "ZW"
        ]
    },
    "schedule":{
       "type":"recurring",
       "yearDay":null,
       "weekDays":[
          1,
          3,
          5
       ],
       "dateEnd":null,
       "repeat":"week",
       "monthDay":null,
       "time":{
          "hour":20,
          "minute":0,
          "second":0
       },
       "dateStart":{
          "month":6,
          "year":2020,
          "day":15
       }
    }
}
```
</details>

## Check whether a campaign has been sent

To check whether a campaign has been sent or not given the `schedule` metadata, it is up to the users to implement their heuristics. But a general guideline is to update a `lastSent` timestamp field when a campaign has been processed by a worker. And the worker need to check the `lastSent` before start processing it to avoid duplicates.

A one-time campaign example is easy, if the schedule is `2020-06-30 12:00:00`, and a worker processes it and mark a `lastSent` timestamp equivalent to `2020-06-30 12:30:15`. Then when other worker see the campaign will skip it because the `lastSent` is greater than the schedule sent.

A recurring campaign example is a bit more tricky, if the schedule is repeating every month of 15th at 15:00:00, and a worker processes it and mark a `lastSent` of `2020-06-15 15:20:40`. Then when other worker see the campaign will skip it because `lastSent` is greater than current month 15th at 15:00:00. Same thing applied to other recurring types.