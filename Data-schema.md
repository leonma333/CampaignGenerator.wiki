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

``` TypeScript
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

    ``` TypeScript
    {
        ops: [
            {
            
    ```
</details>

<details>
    <summary>Click to see example 3 data</summary>

    ``` TypeScript
    {
        ops: [
            {
            
    ```
</details>

## Check whether a campaign has been sent

To check whether a campaign has been sent or not given the `schedule` metadata, it is up to the users to implement their heuristics. But a general guideline is to update a `lastSent` timestamp field when a campaign has been processed by a worker. And the worker need to check the `lastSent` before start processing it to avoid duplicates.

A one-time campaign example is easy, if the schedule is `2020-06-30 12:00:00`, and a worker processes it and mark a `lastSent` timestamp equivalent to `2020-06-30 12:30:15`. Then when other worker see the campaign will skip it because the `lastSent` is greater than the schedule sent.

A recurring campaign example is a bit more tricky, if the schedule is repeating every month of 15th at 15:00:00, and a worker processes it and mark a `lastSent` of `2020-06-15 15:20:40`. Then when other worker see the campaign will skip it because `lastSent` is greater than current month 15th at 15:00:00. Same thing applied to other recurring types.