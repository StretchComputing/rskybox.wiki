__NOTOC__
===Description===
Get a list of crash detects.

===Resource URI===
https://mobilePulse.tr-sandbox.appspot.com/rest/crashDetects

===Method===
HTTPS GET

===Authentication Required===
No

===Authorization===
Currently open to all users.

===Parameters===
status: Optional. Possible values include: [new, archived, all]. 'new' is the default.
Example: https://tr-sandbox.appspot.com/rest/crashDetects?status=archived

===Returns===
* 20     Success<br>
* 500   Internal Server Error

===JSON Returned===
<code>
{<br>
"apiStatus" : "<status message of request>",  // contains success indication or error message if API request fails<br>
"crashDetects" : [ {"id" : "<crash_detect_id>", "summary" : "<summary_message>", "date" : "<detected_date>", "userName" : "<user_name>", "instanceUrl" : "<instance_url>", "status" : "<status>"},<br>
{"id" : "<crash_detect_id>", "summary" : "<summary_message>", "date" : "<detected_date>", "userName" : "<user_name>", "instanceUrl" : "<instance_url>", "status" : "<status>"}, ...]<br>
}
     // Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor 'value' are returned in the JSON object.
     // status options: [new, archived]
     // date: returns format MM/dd/yy kk:mm  (e.g. 7/4/11 14:45)
</code>

===apiStatus Values===
* 100   SUCCESS
* 400   INVALID_STATUS_PARAMETER
