<a href="http://www.tanjiti.com/modsecurity_crs.html">来源</a>
<div>
<div style="word-wrap: break-word; -webkit-nbsp-mode: space; -webkit-line-break: after-white-space;"><div style="line-height: 28px; text-align: left; font-size: 32px;">1.基础规则集</div><div style="line-height: 28px; font-size: 16px; text-align: left;"><table border="1" cellpadding="1" cellspacing="1" width="80%"><tbody><tr><td>&nbsp;modsecurity_crs_20_protocol_violations.conf</td><td>24条规则&nbsp;<br><div><table border="1" cellpadding="2" cellspacing="0" width="100%"><tbody><tr><td valign="top">960911</td><td valign="top">阶段1检测，不符合规范的HTTP Request Line</td></tr><tr><td valign="top">981227</td><td valign="top">阶段5检测，WEBSERVER_ERROR_LOG 服务器错误<br>
Invalid URI in request</td></tr><tr><td valign="top">960000</td><td valign="top">阶段2检测，异常的文件名，文件名包含<br>
单引号，双引号，分号，等号，反斜杠</td></tr><tr><td valign="top">960912</td><td valign="top">阶段2检测，REQBODY_ERROR<br>
请求体解析错误</td></tr><tr><td valign="top">960914</td><td valign="top">阶段2检测，MULTIPART_STRICT_ERROR&nbsp;<br>
multipart类型的请求体解析错误</td></tr><tr><td valign="top">960915</td><td valign="top">阶段2检测，MULTIPART_UNMATCHED_BOUNDARY<br><div>multipart类型的请求体解析错误</div></td></tr><tr><td valign="top">960016</td><td valign="top">阶段1检测，Content-Length不是数字</td></tr><tr><td valign="top">960011</td><td valign="top">阶段1检测，request_method取值范围限定</td></tr><tr><td valign="top">960012</td><td valign="top">阶段1检测，POST请求，Content-Length为0</td></tr><tr><td valign="top">960902</td><td valign="top"><div>阶段1检测，Content-Encoding等于Identity</div></td></tr><tr><td valign="top">960022</td><td valign="top"><div>阶段1检测，Expect包含100-continue</div></td></tr><tr><td valign="top">960020</td><td valign="top">阶段2检测，Pragma取值no-cache时，没有Cache-Control头</td></tr><tr><td valign="top">958291</td><td valign="top"><div>阶段2检测, Range取值以 bytes=0-开始</div></td></tr><tr><td valign="top">958230</td><td valign="top"><div>阶段2检测, Range 或者 Request-Range取值格式为</div><div>(\d+)\-(\d+)\,</div></td></tr><tr><td valign="top">958231</td><td valign="top"><div>阶段2检测,Range 或者 Request-Range取值格式为</div><div>^bytes=(\d+)?\-(\d+)?\,\s?(\d+)?\-(\d+)?\,\s?(\d+)?\-(\d+)?\,\s?(\d+)?\-(\d+)?\,\s?(\d+)?\-(\d+)?\,</div></td></tr><tr><td valign="top">958295</td><td valign="top">阶段2检测，Connection取值格式为<br>
\b(keep-alive|close),\s?(keep-alive|close)\b</td></tr><tr><td valign="top">950107</td><td valign="top">阶段2检测，REQUEST_URI取值格式为<br>
\%((?!$|\W)|[0-9a-fA-F]{2}|u[0-9a-fA-F]{4})<br>
是否符合validateUrlEncoding</td></tr><tr><td valign="top">950109</td><td valign="top">阶段2检测，ARGS取值格式为<br>
\%((?!$|\W)|[0-9a-fA-F]{2}|u[0-9a-fA-F]{4})<br>
实际是多重编码的检测（ARGS本身就是url解码后的）</td></tr><tr><td valign="top">950108</td><td valign="top"><div>阶段2检测，Content-Type取值为</div><div>^(application\/x-www-form-urlencoded|text\/xml)(?:;(?:\s?charset\s?=\s?[\w\d\-]{1,18})?)??$</div><div>&nbsp;REQUEST_BODY|XML:/*</div><div>是否符合validateUrlEncoding</div></td></tr><tr><td valign="top">950801</td><td valign="top">阶段2检测，当modsecurity_crs_10_config.conf中TX:CRS_VALIDATE_UTF8_ENCODING =1的情况下，验证<br>
REQUEST_FILENAME|ARGS|ARGS_NAMES<br>
是否符合validateUtf8Encoding<br></td></tr><tr><td valign="top">950116</td><td valign="top">阶段2检测， REQUEST_URI|REQUEST_BODY<br>
的取值格式为<br>
\%u[fF]{2}[0-9a-fA-F]{2}&nbsp;</td></tr><tr><td valign="top">960014</td><td valign="top">阶段2检测，REQUEST_URI_RAW 的的不是以<br>
http://%{SERVER_NAME}<br>
开头</td></tr><tr><td valign="top">960901</td><td valign="top">阶段2检测，检查GET/POST参数值，参数名，请求头（不包括Referer）是否有无效字符<br>
validateByteRange 1-255</td></tr><tr><td valign="top">960018</td><td valign="top">阶段2检测，当modsecurity_crs_10_config.conf中<br>
TX:PARANOID_MODE 为1时，检查request_uri,request_body,请求头（不包括referer）是否有无效字符<br>
validateByteRange 32-126<br>
&nbsp;</td></tr></tbody></table><div><br></div></div></td></tr><tr><td>&nbsp;modsecurity_crs_21_protocol_anomalies.conf</td><td>&nbsp;9条规则<br><table border="1" cellpadding="2" cellspacing="0" width="100%"><tbody><tr><td valign="top">960008</td><td valign="top">阶段2检测，Host头为空</td></tr><tr><td valign="top">960007</td><td valign="top">阶段2检测，Host取值为空</td></tr><tr><td valign="top">960009</td><td valign="top"><div>阶段2检测，User-Agent头为空</div></td></tr><tr><td valign="top">960006</td><td valign="top"><div>阶段2检测，User-Agent取值为空</div></td></tr><tr><td valign="top">960904</td><td valign="top">阶段1检测， Content-Length不为0，但没有Content-Type</td></tr><tr><td valign="top">960017</td><td valign="top">阶段2检测，Host为IP地址</td></tr><tr><td valign="top">960015</td><td valign="top">阶段2检测，非OPTIONS请求方法，Accept头为空</td></tr><tr><td valign="top">960021</td><td valign="top"><div>阶段2检测，非OPTIONS请求方法，Accept取值为空</div></td></tr><tr><td valign="top">960913</td><td valign="top">阶段5检测，RESPONSE_STATUS响应状态码为400</td></tr></tbody></table><div><br></div></td></tr><tr><td>&nbsp;modsecurity_crs_23_request_limits.conf</td><td>&nbsp;6条规则<br><table border="1" cellpadding="2" cellspacing="0" width="100%"><tbody><tr><td valign="top">960209</td><td valign="top">阶段2检测，参数名太长<br>
在modsecurity_crs_10_config.conf中设置<br>
ARG_NAME_LENGTH<br><br></td></tr><tr><td valign="top">960208</td><td valign="top">阶段2检测，参数值太长<br><div>在modsecurity_crs_10_config.conf中设置</div>
ARG_LENGTH</td></tr><tr><td valign="top">960335</td><td valign="top">阶段2检测，参数个数太多<br><div>在modsecurity_crs_10_config.conf中设置</div>
MAX_NUM_ARGS</td></tr><tr><td valign="top">960341</td><td valign="top">阶段2检测，参数的总大小太大<br>
TOTAL_ARG_LENGTH&nbsp;</td></tr><tr><td valign="top">960342</td><td valign="top">阶段2检测，上传文件太大<br><div>在modsecurity_crs_10_config.conf中设置</div>
MAX_FILE_SIZE</td></tr><tr><td valign="top">960343</td><td valign="top">阶段2检测，上传文件的总大小太大<br><div>在modsecurity_crs_10_config.conf中设置</div>
COMBINED_FILE_SIZES</td></tr></tbody></table><div><br></div></td></tr><tr><td>&nbsp;modsecurity_crs_30_http_policy.conf</td><td>&nbsp;5条规则<br><table border="1" cellpadding="2" cellspacing="0" width="100%"><tbody><tr><td valign="top">960032</td><td valign="top">阶段1检测，请求方法是否为允许的请求方法<br><div>在modsecurity_crs_10_config.conf中设置</div>
tx.allowed_methods</td></tr><tr><td valign="top">960010</td><td valign="top">阶段1检测，非GET|HEAD|PROPFIND|OPTIONS的 HTTP请求的Content-Type是否为允许的范围<br><div>在modsecurity_crs_10_config.conf中设置</div>
tx.allowed_request_content_type</td></tr><tr><td valign="top">960034</td><td valign="top">阶段1检测，http协议是否为允许的协议版本<br><div>在modsecurity_crs_10_config.conf中设置</div>
tx.allowed_http_versions</td></tr><tr><td valign="top">960035</td><td valign="top">阶段2检测，REQUEST_BASENAME&nbsp;\.(.*)$ 文件后缀是否为<br><div>在modsecurity_crs_10_config.conf中设置</div>
tx.restricted_extensions</td></tr><tr><td valign="top">960038</td><td valign="top">阶段2检测，REQUEST_HEADERS_NAMES 是否为允许的请求头<br><div>在modsecurity_crs_10_config.conf中设置</div>
tx.restricted_headers</td></tr></tbody></table><div><br></div></td></tr><tr><td>&nbsp;modsecurity_crs_35_bad_robots.conf<br>
&nbsp;modsecurity_35_bad_robots.conf<br><div>modsecurity_35_bad_scanners.conf</div></td><td>&nbsp;4条规则<br><table border="1" cellpadding="2" cellspacing="0" width="100%"><tbody><tr><td valign="top">990002</td><td valign="top">阶段2检测，ua符合modsecurity_35_bad_scanners.conf 扫描器的UA特征</td></tr><tr><td valign="top">990901</td><td valign="top">阶段2检测， 存在acunetix-product请求头</td></tr><tr><td valign="top">990902</td><td valign="top">阶段2检测，REQUEST_FILENAME包含nessustest appscan_fingerprint</td></tr><tr><td valign="top">990012</td><td valign="top"><div>阶段2检测，ua符合modsecurity_35_bad_robots.conf恶意爬虫UA特征</div></td></tr></tbody></table><div><br></div></td></tr><tr><td>&nbsp;modsecurity_crs_40_generic_attacks.conf<br>
modsecurity_40_generic_attacks.data</td><td>&nbsp;25条规则<br><table border="1" cellpadding="2" cellspacing="0" width="100%"><tbody><tr><td valign="top">950907</td><td valign="top">阶段2检测,系统命令执行</td></tr><tr><td valign="top">960024</td><td valign="top">阶段2检测,命令执行,<br>
&nbsp; 检查参数(GET/POST) 是不是连续的4个非字符 "\W{4,}"</td></tr><tr><td valign="top">950008</td><td valign="top">阶段2检测,Coldfusion Injection</td></tr><tr><td valign="top">950010</td><td valign="top">阶段2检测,LDAP Injection</td></tr><tr><td valign="top">950011</td><td valign="top">阶段2检测,SSI injection</td></tr><tr><td valign="top">950018</td><td valign="top">阶段2检测,PDF XSS</td></tr><tr><td valign="top">950019</td><td valign="top">阶段2检测,Email Injection</td></tr><tr><td valign="top">950012</td><td valign="top">阶段1检测,HTTP Request Smuggling<br>
检查请求头Content-Length|Transfer-Encoding) 是否包含逗号,</td></tr><tr><td valign="top">950910</td><td valign="top">阶段2检测, HTTP响应拆分</td></tr><tr><td valign="top">950911</td><td valign="top">阶段2检测,&nbsp;HTTP响应拆分</td></tr><tr><td valign="top">950117</td><td valign="top">阶段2检测, 远程文件包含<br>
检查参数(GET/POST) "^(?i)(?:ht|f)tps?:\/\/(\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3})"</td></tr><tr><td valign="top">950118</td><td valign="top">阶段2检测,远程文件包含<br><br></td></tr><tr><td valign="top">950119</td><td valign="top"><div>阶段2检测,远程文件包含</div></td></tr><tr><td valign="top">950120</td><td valign="top"><div>阶段2检测,远程文件包含</div></td></tr><tr><td valign="top">981133</td><td valign="top">阶段2检测<br><br>
匹配命中modsecurity_40_generic_attacks.data的次数<br>
tx.pm_score=+1</td></tr><tr><td valign="top">981134</td><td valign="top">阶段2检测,与981133一起,计算TX:PM_SCORE "@eq 0"</td></tr><tr><td valign="top">950009</td><td valign="top">阶段2检测,会话固定</td></tr><tr><td valign="top">950003</td><td valign="top"><div>阶段2检测,会话固定</div></td></tr><tr><td valign="top">950000</td><td valign="top"><div>阶段2检测,会话固定</div></td></tr><tr><td valign="top">950005</td><td valign="top">阶段2检测,访问敏感信息<br>
&nbsp;"(?:\b(?:\.(?:ht(?:access|passwd|group)|www_?acl)|global\.asa|httpd\.conf|boot\.ini)\b|\/etc\/)"</td></tr><tr><td valign="top">950002</td><td valign="top">阶段2检测,系统命令执行<br>
"\b(?:(?:n(?:map|et|c)|w(?:guest|sh)|telnet|rcmd|ftp)\.exe\b|cmd(?:(?:32)?\.exe\b|\b\W*?\/c))"</td></tr><tr><td valign="top">950006</td><td valign="top">阶段2检测,系统命令执行<br>
"(?:\b(?:(?:n(?:et(?:\b\W+?\blocalgroup|\.exe)|(?:map|c)\.exe)|t(?:racer(?:oute|t)|elnet\.exe|clsh8?|ftp)|(?:w(?:guest|sh)|rcmd|ftp)\.exe|echo\b\W*?\by+)\b|c(?:md(?:(?:\.exe|32)\b|\b\W*?\/c)|d(?:\b\W*?[\\/]|\W*?\.\.)|hmod.{0,40}?\+.{0,3}x))|[\;\|\`]\W*?\b(?:(?:c(?:h(?:grp|mod|own|sh)|md|pp)|p(?:asswd|ython|erl|ing|s)|n(?:asm|map|c)|f(?:inger|tp)|(?:kil|mai)l|(?:xte)?rm|ls(?:of)?|telnet|uname|echo|id)\b|g(?:\+\+|cc\b)))"</td></tr><tr><td valign="top">959151</td><td valign="top">阶段2检测,PHP代码执行<br>
&lt;\?(?!xml)</td></tr><tr><td valign="top">958976</td><td valign="top">阶段2检测 ,PHP代码执行<br>
"(?i)(?:\b(?:f(?:tp_(?:nb_)?f?(?:ge|pu)t|get(?:s?s|c)|scanf|write|open|read)|gz(?:(?:encod|writ)e|compress|open|read)|s(?:ession_start|candir)|read(?:(?:gz)?file|dir)|move_uploaded_file|(?:proc_|bz)open|call_user_func)|\$_(?:(?:pos|ge)t|session))\b"</td></tr><tr><td valign="top">958977</td><td valign="top">阶段2检测,PHP代码执行<br>
查询字符串 "@pm allow_url_include= safe_mode= suhosin.simulation= disable_functions= open_basedir= auto_prepend_file= php://input"</td></tr></tbody></table><div><br></div></td></tr><tr><td>&nbsp;modsecurity_crs_41_sql_injection_attacks.conf</td><td>&nbsp;55条规则,sql注入<br><table border="1" cellpadding="2" cellspacing="0" width="100%"><tbody><tr><td valign="top">981231</td><td valign="top">阶段2检测，sql注释<br>
(/\*!?|\*/|[';]--|--[\s\r\n\v\f]|(?:--[^-]*?-)|([^\-&amp;])#.*?[\s\r\n\v\f]|;?\\x00)</td></tr><tr><td valign="top">981260</td><td valign="top">阶段2检测，十六进制<br>
(?i:(?:\A|[^\d])0x[a-f\d]{3,}[a-f\d]*)+</td></tr><tr><td valign="top">981318</td><td valign="top">阶段2检测， 探测字符<br>
^[\"'`´’‘;]+|[\"'`´’‘;]+$</td></tr><tr><td valign="top">981319</td><td valign="top">阶段2检测，sql操作符<br>
"(?i:(\!\=|\&amp;\&amp;|\|\||&gt;&gt;|&lt;&lt;|&gt;=|&lt;=|&lt;&gt;|&lt;=&gt;|xor|rlike|regexp|isnull)|(?:not\s+between\s+0\s+and)|(?:is\s+null)|(like\s+null)|(?:(?:^|\W)in[+\s]*\([\s\d\"]+[^()]*\))|(?:xor|&lt;&gt;|rlike(?:\s+binary)?)|(?:regexp\s+binary))</td></tr><tr><td valign="top">950901</td><td valign="top">阶段2检测，sql探测<br>
(?i:([\s'\"`´’‘\(\)]*?)\b([\d\w]++)([\s'\"`´’‘\(\)]*?)(?:(?:=|&lt;=&gt;|r?like|sounds\s+like|regexp)([\s'\"`´’‘\(\)]*?)\2\b|(?:!=|&lt;=|&gt;=|&lt;&gt;|&lt;|&gt;|\^|is\s+not|not\s+like|not\s+regexp)([\s'\"`´’‘\(\)]*?)(?!\2)([\d\w]+)\b))</td></tr><tr><td valign="top">981320</td><td valign="top">阶段2检测，数据库元信息探测<br>
(?i:(?:m(?:s(?:ysaccessobjects|ysaces|ysobjects|ysqueries|ysrelationships|ysaccessstorage|ysaccessxml|ysmodules|ysmodules2|db)|aster\.\.sysdatabases|ysql\.db)|s(?:ys(?:\.database_name|aux)|chema(?:\W*\(|_name)|qlite(_temp)?_master)|d(?:atabas|b_nam)e\W*\(|information_schema|pg_(catalog|toast)|northwind|tempdb))<br><br></td></tr><tr><td valign="top">981300-981317</td><td valign="top">阶段2检测，根据SQL 关键字，累计计算分数<br>
select show top distinct from dual where group by order having limit offset union rownum as (case<br>
setvar:tx.sqli_select_statement_count=+1,setvar:tx.sql_injection_score=+1<br>
当分数大于等于3时进行阻塞，TX:SQLI_SELECT_STATEMENT_COUNT "@ge 3"</td></tr><tr><td valign="top">950007</td><td valign="top">阶段2检测，SQL盲注<br>
(?i:(?:\b(?:(?:s(?:ys\.(?:user_(?:(?:t(?:ab(?:_column|le)|rigger)|object|view)s|c(?:onstraints|atalog))|all_tables|tab)|elect\b.{0,40}\b(?:substring|users?|ascii))|m(?:sys(?:(?:queri|ac)e|relationship|column|object)s|ysql\.(db|user))|c(?:onstraint_type|harindex)|waitfor\b\W*?\bdelay|attnotnull)\b|(?:locate|instr)\W+\()|\@\@spid\b)|\b(?:(?:s(?:ys(?:(?:(?:process|tabl)e|filegroup|object)s|c(?:o(?:nstraint|lumn)s|at)|dba|ibm)|ubstr(?:ing)?)|user_(?:(?:(?:constrain|objec)t|tab(?:_column|le)|ind_column|user)s|password|group)|a(?:tt(?:rel|typ)id|ll_objects)|object_(?:(?:nam|typ)e|id)|pg_(?:attribute|class)|column_(?:name|id)|xtype\W+\bchar|mb_users|rownum)\b|t(?:able_name\b|extpos\W+\()))</td></tr><tr><td valign="top">950001</td><td valign="top">阶段2检测，SQL注入<br>
(?i:\b(?:(?:s(?:t(?:d(?:dev(_pop|_samp)?)?|r(?:_to_date|cmp))|u(?:b(?:str(?:ing(_index)?)?|(?:dat|tim)e)|m)|e(?:c(?:_to_time|ond)|ssion_user)|ys(?:tem_user|date)|ha(1|2)?|oundex|chema|ig?n|pace|qrt)|i(?:s(null|_(free_lock|ipv4_compat|ipv4_mapped|ipv4|ipv6|not_null|not|null|used_lock))?|n(?:et6?_(aton|ntoa)|s(?:ert|tr)|terval)?|f(null)?)|u(?:n(?:compress(?:ed_length)?|ix_timestamp|hex)|tc_(date|time|timestamp)|p(?:datexml|per)|uid(_short)?|case|ser)|l(?:o(?:ca(?:l(timestamp)?|te)|g(2|10)?|ad_file|wer)|ast(_day|_insert_id)?|e(?:(?:as|f)t|ngth)|case|trim|pad|n)|t(?:ime(stamp|stampadd|stampdiff|diff|_format|_to_sec)?|o_(base64|days|seconds|n?char)|r(?:uncate|im)|an)|m(?:a(?:ke(?:_set|date)|ster_pos_wait|x)|i(?:(?:crosecon)?d|n(?:ute)?)|o(?:nth(name)?|d)|d5)|r(?:e(?:p(?:lace|eat)|lease_lock|verse)|o(?:w_count|und)|a(?:dians|nd)|ight|trim|pad)|f(?:i(?:eld(_in_set)?|nd_in_set)|rom_(base64|days|unixtime)|o(?:und_rows|rmat)|loor)|a(?:es_(?:de|en)crypt|s(?:cii(str)?|in)|dd(?:dat|tim)e|(?:co|b)s|tan2?|vg)|p(?:o(?:sition|w(er)?)|eriod_(add|diff)|rocedure_analyse|assword|i)|b(?:i(?:t_(?:length|count|x?or|and)|n(_to_num)?)|enchmark)|e(?:x(?:p(?:ort_set)?|tract(value)?)|nc(?:rypt|ode)|lt)|v(?:a(?:r(?:_(?:sam|po)p|iance)|lues)|ersion)|g(?:r(?:oup_conca|eates)t|et_(format|lock))|o(?:(?:ld_passwo)?rd|ct(et_length)?)|we(?:ek(day|ofyear)?|ight_string)|n(?:o(?:t_in|w)|ame_const|ullif)|(rawton?)?hex(toraw)?|qu(?:arter|ote)|(pg_)?sleep|year(week)?|d?count|xmltype|hour)\W*\(|\b(?:(?:s(?:elect\b(?:.{1,100}?\b(?:(?:length|count|top)\b.{1,100}?\bfrom|from\b.{1,100}?\bwhere)|.*?\b(?:d(?:ump\b.*\bfrom|ata_type)|(?:to_(?:numbe|cha)|inst)r))|p_(?:sqlexec|sp_replwritetovarbin|sp_help|addextendedproc|is_srvrolemember|prepare|sp_password|execute(?:sql)?|makewebtask|oacreate)|ql_(?:longvarchar|variant))|xp_(?:reg(?:re(?:movemultistring|ad)|delete(?:value|key)|enum(?:value|key)s|addmultistring|write)|terminate|xp_servicecontrol|xp_ntsec_enumdomains|xp_terminate_process|e(?:xecresultset|numdsn)|availablemedia|loginconfig|cmdshell|filelist|dirtree|makecab|ntsec)|u(?:nion\b.{1,100}?\bselect|tl_(?:file|http))|d(?:b(?:a_users|ms_java)|elete\b\W*?\bfrom)|group\b.*\bby\b.{1,100}?\bhaving|open(?:rowset|owa_util|query)|load\b\W*?\bdata\b.*\binfile|(?:n?varcha|tbcreato)r|autonomous_transaction)\b|i(?:n(?:to\b\W*?\b(?:dump|out)file|sert\b\W*?\binto|ner\b\W*?\bjoin)\b|(?:f(?:\b\W*?\(\W*?\bbenchmark|null\b)|snull\b)\W*?\()|print\b\W*?\@\@|cast\b\W*?\()|c(?:(?:ur(?:rent_(?:time(?:stamp)?|date|user)|(?:dat|tim)e)|h(?:ar(?:(?:acter)?_length|set)?|r)|iel(?:ing)?|ast|r32)\W*\(|o(?:(?:n(?:v(?:ert(?:_tz)?)?|cat(?:_ws)?|nection_id)|(?:mpres)?s|ercibility|alesce|t)\W*\(|llation\W*\(a))|d(?:(?:a(?:t(?:e(?:(_(add|format|sub))?|diff)|abase)|y(name|ofmonth|ofweek|ofyear)?)|e(?:(?:s_(de|en)cryp|faul)t|grees|code)|ump)\W*\(|bms_\w+\.\b)|(?:;\W*?\b(?:shutdown|drop)|\@\@version)\b|\butl_inaddr\b|\bsys_context\b|'(?:s(?:qloledb|a)|msdasql|dbo)'))</td></tr><tr><td valign="top">959070</td><td valign="top">阶段2检测，SQL注入<br>
\b(?i:having)\b\s+(\d{1,10}|'[^=]{1,10}')\s*?[=&lt;&gt;]|(?i:\bexecute(\s{1,5}[\w\.$]{1,5}\s{0,3})?\()|\bhaving\b ?(?:\d{1,10}|[\'\"][^=]{1,10}[\'\"]) ?[=&lt;&gt;]+|(?i:\bcreate\s+?table.{0,20}?\()|(?i:\blike\W*?char\W*?\()|(?i:(?:(select(.*?)case|from(.*?)limit|order\sby)))|exists\s(\sselect|select\Sif(null)?\s\(|select\Stop|select\Sconcat|system\s\(|\b(?i:having)\b\s+(\d{1,10})|'[^=]{1,10}')</td></tr><tr><td valign="top">959071</td><td valign="top">阶段2检测，SQL注入<br>
(?i:\bor\b ?(?:\d{1,10}|[\'\"][^=]{1,10}[\'\"]) ?[=&lt;&gt;]+|(?i:'\s+x?or\s+.{1,20}[+\-!&lt;&gt;=])|\b(?i:x?or)\b\s+(\d{1,10}|'[^=]{1,10}')|\b(?i:x?or)\b\s+(\d{1,10}|'[^=]{1,10}')\s*?[=&lt;&gt;])</td></tr><tr><td valign="top">959072</td><td valign="top">阶段2检测，SQL注入<br>
(?i)\b(?i:and)\b\s+(\d{1,10}|'[^=]{1,10}')\s*?[=]|\b(?i:and)\b\s+(\d{1,10}|'[^=]{1,10}')\s*?[&lt;&gt;]|\band\b ?(?:\d{1,10}|[\'\"][^=]{1,10}[\'\"]) ?[=&lt;&gt;]+|\b(?i:and)\b\s+(\d{1,10}|'[^=]{1,10}')</td></tr><tr><td valign="top">950908</td><td valign="top"><div>阶段2检测，SQL注入</div><div>(?i:\b(?:coalesce\b|root\@))</div></td></tr><tr><td valign="top">959073</td><td valign="top"><div>阶段2检测，SQL注入</div><div>(?i:(?:(?:s(?:t(?:d(?:dev(_pop|_samp)?)?|r(?:_to_date|cmp))|u(?:b(?:str(?:ing(_index)?)?|(?:dat|tim)e)|m)|e(?:c(?:_to_time|ond)|ssion_user)|ys(?:tem_user|date)|ha(1|2)?|oundex|chema|ig?n|pace|qrt)|i(?:s(null|_(free_lock|ipv4_compat|ipv4_mapped|ipv4|ipv6|not_null|not|null|used_lock))?|n(?:et6?_(aton|ntoa)|s(?:ert|tr)|terval)?|f(null)?)|u(?:n(?:compress(?:ed_length)?|ix_timestamp|hex)|tc_(date|time|timestamp)|p(?:datexml|per)|uid(_short)?|case|ser)|l(?:o(?:ca(?:l(timestamp)?|te)|g(2|10)?|ad_file|wer)|ast(_day|_insert_id)?|e(?:(?:as|f)t|ngth)|case|trim|pad|n)|t(?:ime(stamp|stampadd|stampdiff|diff|_format|_to_sec)?|o_(base64|days|seconds|n?char)|r(?:uncate|im)|an)|m(?:a(?:ke(?:_set|date)|ster_pos_wait|x)|i(?:(?:crosecon)?d|n(?:ute)?)|o(?:nth(name)?|d)|d5)|r(?:e(?:p(?:lace|eat)|lease_lock|verse)|o(?:w_count|und)|a(?:dians|nd)|ight|trim|pad)|f(?:i(?:eld(_in_set)?|nd_in_set)|rom_(base64|days|unixtime)|o(?:und_rows|rmat)|loor)|a(?:es_(?:de|en)crypt|s(?:cii(str)?|in)|dd(?:dat|tim)e|(?:co|b)s|tan2?|vg)|p(?:o(?:sition|w(er)?)|eriod_(add|diff)|rocedure_analyse|assword|i)|b(?:i(?:t_(?:length|count|x?or|and)|n(_to_num)?)|enchmark)|e(?:x(?:p(?:ort_set)?|tract(value)?)|nc(?:rypt|ode)|lt)|v(?:a(?:r(?:_(?:sam|po)p|iance)|lues)|ersion)|g(?:r(?:oup_conca|eates)t|et_(format|lock))|o(?:(?:ld_passwo)?rd|ct(et_length)?)|we(?:ek(day|ofyear)?|ight_string)|n(?:o(?:t_in|w)|ame_const|ullif)|(rawton?)?hex(toraw)?|qu(?:arter|ote)|(pg_)?sleep|year(week)?|d?count|xmltype|hour)\W*?\(|\b(?:(?:s(?:elect\b(?:.{1,100}?\b(?:(?:length|count|top)\b.{1,100}?\bfrom|from\b.{1,100}?\bwhere)|.*?\b(?:d(?:ump\b.*?\bfrom|ata_type)|(?:to_(?:numbe|cha)|inst)r))|p_(?:sqlexec|sp_replwritetovarbin|sp_help|addextendedproc|is_srvrolemember|prepare|sp_password|execute(?:sql)?|makewebtask|oacreate)|ql_(?:longvarchar|variant))|xp_(?:reg(?:re(?:movemultistring|ad)|delete(?:value|key)|enum(?:value|key)s|addmultistring|write)|terminate|xp_servicecontrol|xp_ntsec_enumdomains|xp_terminate_process|e(?:xecresultset|numdsn)|availablemedia|loginconfig|cmdshell|filelist|dirtree|makecab|ntsec)|u(?:nion\b.{1,100}?\bselect|tl_(?:file|http))|d(?:b(?:a_users|ms_java)|elete\b\W*?\bfrom)|group\b.*?\bby\b.{1,100}?\bhaving|open(?:rowset|owa_util|query)|load\b\W*?\bdata\b.*?\binfile|(?:n?varcha|tbcreato)r|autonomous_transaction)\b|i(?:n(?:to\b\W*?\b(?:dump|out)file|sert\b\W*?\binto|ner\b\W*?\bjoin)\b|(?:f(?:\b\W*?\(\W*?\bbenchmark|null\b)|snull\b)\W*?\()|print\b\W*?\@\@|cast\b\W*?\()|c(?:(?:ur(?:rent_(?:time(?:stamp)?|date|user)|(?:dat|tim)e)|h(?:ar(?:(?:acter)?_length|set)?|r)|iel(?:ing)?|ast|r32)\W*?\(|o(?:(?:n(?:v(?:ert(?:_tz)?)?|cat(?:_ws)?|nection_id)|(?:mpres)?s|ercibility|alesce|t)\W*?\(|llation\W*?\(a))|d(?:(?:a(?:t(?:e(?:(_(add|format|sub))?|diff)|abase)|y(name|ofmonth|ofweek|ofyear)?)|e(?:(?:s_(de|en)cryp|faul)t|grees|code)|ump)\W*?\(|bms_\w+\.\b)|(?:;\W*?\b(?:shutdown|drop)|\@\@version)\b|\butl_inaddr\b|\bsys_context\b|'(?:s(?:qloledb|a)|msdasql|dbo)'))</div></td></tr><tr><td valign="top">981172</td><td valign="top">阶段2检测，特殊字符检测到<br>
([\~\!\@\#\$\%\^\&amp;\*\(\)\-\+\=\{\}\[\]\|\:\;\"\'\´\’\‘\`\&lt;\&gt;].*?){8,}</td></tr><tr><td valign="top">981173</td><td valign="top">阶段2检测，特殊字符检测到<br>
([\~\!\@\#\$\%\^\&amp;\*\(\)\-\+\=\{\}\[\]\|\:\;\"\'\´\’\‘\`\&lt;\&gt;].*?){4,}</td></tr><tr><td valign="top">981272</td><td valign="top">阶段2检测， SQL盲注<br>
(?i:(sleep\((\s*?)(\d*?)(\s*?)\)|benchmark\((.*?)\,(.*?)\)))</td></tr><tr><td valign="top">981244</td><td valign="top">阶段2检测，SQL注入<br>
(?i:(?i:\d[\"'`´’‘]\s+[\"'`´’‘]\s+\d)|(?:^admin\s*?[\"'`´’‘]|(\/\*)+[\"'`´’‘]+\s?(?:--|#|\/\*|{)?)|(?:[\"'`´’‘]\s*?\b(x?or|div|like|between|and)\b\s*?[+&lt;&gt;=(),-]\s*?[\d\"'`´’‘])|(?:[\"'`´’‘]\s*?[^\w\s]?=\s*?[\"'`´’‘])|(?:[\"'`´’‘]\W*?[+=]+\W*?[\"'`´’‘])|(?:[\"'`´’‘]\s*?[!=|][\d\s!=+-]+.*?[\"'`´’‘(].*?$)|(?:[\"'`´’‘]\s*?[!=|][\d\s!=]+.*?\d+$)|(?:[\"'`´’‘]\s*?like\W+[\w\"'`´’‘(])|(?:\sis\s*?0\W)|(?:where\s[\s\w\.,-]+\s=)|(?:[\"'`´’‘][&lt;&gt;~]+[\"'`´’‘]))</td></tr><tr><td valign="top">981255</td><td valign="top"><div>阶段2检测，SQL注入</div>
(?i:(?:\sexec\s+xp_cmdshell)|(?:[\"'`´’‘]\s*?!\s*?[\"'`´’‘\w])|(?:from\W+information_schema\W)|(?:(?:(?:current_)?user|database|schema|connection_id)\s*?\([^\)]*?)|(?:[\"'`´’‘];?\s*?(?:select|union|having)\s*?[^\s])|(?:\wiif\s*?\()|(?:exec\s+master\.)|(?:union select @)|(?:union[\w(\s]*?select)|(?:select.*?\w?user\()|(?:into[\s+]+(?:dump|out)file\s*?[\"'`´’‘]))</td></tr><tr><td valign="top">981257</td><td valign="top">阶段2检测，SQL注入<br>
(?i:(?:,.*?[)\da-f\"'`´’‘][\"'`´’‘](?:[\"'`´’‘].*?[\"'`´’‘]|\Z|[^\"'`´’‘]+))|(?:\Wselect.+\W*?from)|((?:select|create|rename|truncate|load|alter|delete|update|insert|desc)\s*?\(\s*?space\s*?\())"</td></tr><tr><td valign="top">981248</td><td valign="top"><div>阶段2检测，SQL注入</div><div>(?i:(?:@.+=\s*?\(\s*?select)|(?:\d+\s*?(x?or|div|like|between|and)\s*?\d+\s*?[\-+])|(?:\/\w+;?\s+(?:having|and|x?or|div|like|between|and|select)\W)|(?:\d\s+group\s+by.+\()|(?:(?:;|#|--)\s*?(?:drop|alter))|(?:(?:;|#|--)\s*?(?:update|insert)\s*?\w{2,})|(?:[^\w]SET\s*?@\w+)|(?:(?:n?and|x?x?or|div|like|between|and|not |\|\||\&amp;\&amp;)[\s(]+\w+[\s)]*?[!=+]+[\s\d]*?[\"'`´’‘=()]))</div></td></tr><tr><td valign="top">981277</td><td valign="top">阶段2检测，skipfish整数溢出探测<br>
(?i:(?:^(-0000023456|4294967295|4294967296|2147483648|2147483647|0000012345|-2147483648|-2147483649|0000023456|2.2.90738585072007e-308|1e309)$))</td></tr><tr><td valign="top">981250</td><td valign="top"><div>阶段2检测，SQL注入</div>
(?i:(?:(select|;)\s+(?:benchmark|if|sleep)\s*?\(\s*?\(?\s*?\w+))</td></tr><tr><td valign="top">981241</td><td valign="top"><div>阶段2检测，SQL注入</div><div>(?i:(?:[\s()]case\s*?\()|(?:\)\s*?like\s*?\()|(?:having\s*?[^\s]+\s*?[^\w\s])|(?:if\s?\([\d\w]\s*?[=&lt;&gt;~]))</div></td></tr><tr><td valign="top">981252</td><td valign="top">阶段2检测，SQL注入<br>
(?i:(?:alter\s*?\w+.*?character\s+set\s+\w+)|([\"'`´’‘];\s*?waitfor\s+time\s+[\"'`´’‘])|(?:[\"'`´’‘];.*?:\s*?goto))</td></tr><tr><td valign="top">981256</td><td valign="top"><div>阶段2检测，SQL注入</div>
(?i:(?:merge.*?using\s*?\()|(execute\s*?immediate\s*?[\"'`´’‘])|(?:\W+\d*?\s*?having\s*?[^\s\-])|(?:match\s*?[\w(),+-]+\s*?against\s*?\())</td></tr><tr><td valign="top">981245</td><td valign="top">阶段2检测，SQL注入<br>
(?i:(?:union\s*?(?:all|distinct|[(!@]*?)?\s*?[([]*?\s*?select\s+)|(?:\w+\s+like\s+[\"'`´’‘])|(?:like\s*?[\"'`´’‘]\%)|(?:[\"'`´’‘]\s*?like\W*?[\"'`´’‘\d])|(?:[\"'`´’‘]\s*?(?:n?and|x?x?or|div|like|between|and|not |\|\||\&amp;\&amp;)\s+[\s\w]+=\s*?\w+\s*?having\s+)|(?:[\"'`´’‘]\s*?\*\s*?\w+\W+[\"'`´’‘])|(?:[\"'`´’‘]\s*?[^?\w\s=.,;)(]+\s*?[(@\"'`´’‘]*?\s*?\w+\W+\w)|(?:select\s+?[\[\]()\s\w\.,\"'`´’‘-]+from\s+)|(?:find_in_set\s*?\())</td></tr><tr><td valign="top">981276</td><td valign="top"><div>阶段2检测，SQL注入</div>
(?i:(?:(union(.*?)select(.*?)from)))</td></tr><tr><td valign="top">981254</td><td valign="top">阶段2检测，SQL注入<br>
(?i:(?:select\s*?pg_sleep)|(?:waitfor\s*?delay\s?[\"'`´’‘]+\s?\d)|(?:;\s*?shutdown\s*?(?:;|--|#|\/\*|{)))</td></tr><tr><td valign="top">981270</td><td valign="top">阶段2检测，<b><font color="#BC0058">MongoDB注入</font></b><br>
(?i:(?:\[\$(?:ne|eq|lte?|gte?|n?in|mod|all|size|exists|type|slice|x?or|div|like|between|and)\]))</td></tr></tbody></table><div><table border="1" cellpadding="2" cellspacing="0" width="100%"><tbody><tr><td valign="top">981240</td><td valign="top">阶段2检测，SQL注入<br>
(?i:(?:\)\s*?when\s*?\d+\s*?then)|(?:[\"'`´’‘]\s*?(?:#|--|{))|(?:\/\*!\s?\d+)|(?:ch(?:a)?r\s*?\(\s*?\d)|(?:(?:(n?and|x?x?or|div|like|between|and|not)\s+|\|\||\&amp;\&amp;)\s*?\w+\())</td></tr><tr><td valign="top">981249</td><td valign="top">阶段2检测，SQL注入<br>
(?i:(?:[\"'`´’‘]\s+and\s*?=\W)|(?:\(\s*?select\s*?\w+\s*?\()|(?:\*\/from)|(?:\+\s*?\d+\s*?\+\s*?@)|(?:\w[\"'`´’‘]\s*?(?:[-+=|@]+\s*?)+[\d(])|(?:coalesce\s*?\(|@@\w+\s*?[^\w\s])|(?:\W!+[\"'`´’‘]\w)|(?:[\"'`´’‘];\s*?(?:if|while|begin))|(?:[\"'`´’‘][\s\d]+=\s*?\d)|(?:order\s+by\s+if\w*?\s*?\()|(?:[\s(]+case\d*?\W.+[tw]hen[\s(]))</td></tr><tr><td valign="top">981253</td><td valign="top">阶段2检测，SQL存储过程注入<br>
(?i:(?:procedure\s+analyse\s*?\()|(?:;\s*?(declare|open)\s+[\w-]+)|(?:create\s+(procedure|function)\s*?\w+\s*?\(\s*?\)\s*?-)|(?:declare[^\w]+[@#]\s*?\w+)|(exec\s*?\(\s*?@))</td></tr><tr><td valign="top">981242</td><td valign="top"><div>阶段2检测，SQL注入</div><div>(?i:(?:[\"'`´’‘]\s*?(x?or|div|like|between|and)\s*?[\"'`´’‘]?\d)|(?:\\\\x(?:23|27|3d))|(?:^.?[\"'`´’‘]$)|(?:(?:^[\"'`´’‘\\\\]*?(?:[\d\"'`´’‘]+|[^\"'`´’‘]+[\"'`´’‘]))+\s*?(?:n?and|x?x?or|div|like|between|and|not|\|\||\&amp;\&amp;)\s*?[\w\"'`´’‘][+&amp;!@(),.-])|(?:[^\w\s]\w+\s*?[|-]\s*?[\"'`´’‘]\s*?\w)|(?:@\w+\s+(and|x?or|div|like|between|and)\s*?[\"'`´’‘\d]+)|(?:@[\w-]+\s(and|x?or|div|like|between|and)\s*?[^\w\s])|(?:[^\w\s:]\s*?\d\W+[^\w\s]\s*?[\"'`´’‘].)|(?:\Winformation_schema|table_name\W))</div></td></tr><tr><td valign="top">981246</td><td valign="top">阶段2检测，SQL注入<br>
(?i:(?:in\s*?\(+\s*?select)|(?:(?:n?and|x?x?or|div|like|between|and|not |\|\||\&amp;\&amp;)\s+[\s\w+]+(?:regexp\s*?\(|sounds\s+like\s*?[\"'`´’‘]|[=\d]+x))|([\"'`´’‘]\s*?\d\s*?(?:--|#))|(?:[\"'`´’‘][\%&amp;&lt;&gt;^=]+\d\s*?(=|x?or|div|like|between|and))|(?:[\"'`´’‘]\W+[\w+-]+\s*?=\s*?\d\W+[\"'`´’‘])|(?:[\"'`´’‘]\s*?is\s*?\d.+[\"'`´’‘]?\w)|(?:[\"'`´’‘]\|?[\w-]{3,}[^\w\s.,]+[\"'`´’‘])|(?:[\"'`´’‘]\s*?is\s*?[\d.]+\s*?\W.*?[\"'`´’‘]))</td></tr><tr><td valign="top">981251</td><td valign="top">阶段2检测，SQL UDF<br>
(?i:(?:create\s+function\s+\w+\s+returns)|(?:;\s*?(?:select|create|rename|truncate|load|alter|delete|update|insert|desc)\s*?[\[(]?\w{2,}))</td></tr><tr><td valign="top">981247</td><td valign="top">阶段2检测，SQL注入<br>
(?i:(?:[\d\W]\s+as\s*?[\"'`´’‘\w]+\s*?from)|(?:^[\W\d]+\s*?(?:union|select|create|rename|truncate|load|alter|delete|update|insert|desc))|(?:(?:select|create|rename|truncate|load|alter|delete|update|insert|desc)\s+(?:(?:group_)concat|char|load_file)\s?\(?)|(?:end\s*?\);)|([\"'`´’‘]\s+regexp\W)|(?:[\s(]load_file\s*?\())</td></tr><tr><td valign="top">981243</td><td valign="top">阶段2检测，SQL注入<br>
(?i:(?:[\"'`´’‘]\s*?\*.+(?:x?or|div|like|between|and|id)\W*?[\"'`´’‘]\d)|(?:\^[\"'`´’‘])|(?:^[\w\s\"'`´’‘-]+(?&lt;=and\s)(?&lt;=or|xor|div|like|between|and\s)(?&lt;=xor\s)(?&lt;=nand\s)(?&lt;=not\s)(?&lt;=\|\|)(?&lt;=\&amp;\&amp;)\w+\()|(?:[\"'`´’‘][\s\d]*?[^\w\s]+\W*?\d\W*?.*?[\"'`´’‘\d])|(?:[\"'`´’‘]\s*?[^\w\s?]+\s*?[^\w\s]+\s*?[\"'`´’‘])|(?:[\"'`´’‘]\s*?[^\w\s]+\s*?[\W\d].*?(?:#|--))|(?:[\"'`´’‘].*?\*\s*?\d)|(?:[\"'`´’‘]\s*?(x?or|div|like|between|and)\s[^\d]+[\w-]+.*?\d)|(?:[()\*&lt;&gt;%+-][\w-]+[^\w\s]+[\"'`´’‘][^,]))</td></tr></tbody></table><div><br></div></div></td></tr><tr><td>&nbsp;modsecurity_crs_41_xss_attacks.conf</td><td>&nbsp;114条规则,xss</td></tr><tr><td>&nbsp;modsecurity_crs_42_tight_security.conf</td><td>&nbsp;2条规则<br><table border="1" cellpadding="2" cellspacing="0" width="100%"><tbody><tr><td valign="top">950103</td><td valign="top">阶段2检测，目录遍历规则</td></tr><tr><td valign="top">950103</td><td valign="top">阶段2检测，目录遍历规则<br></td></tr></tbody></table><div><br></div></td></tr><tr><td>&nbsp;modsecurity_crs_45_trojans.conf</td><td>&nbsp;3条规则<br><table border="1" cellpadding="2" cellspacing="0" width="100%"><tbody><tr><td valign="top">950110</td><td valign="top">阶段2检测，HEADERS_NAMES为x_(?:key|file)\b</td></tr><tr><td valign="top">950921</td><td valign="top">阶段2检测，REQUEST_FILENAME 为root\.exe</td></tr><tr><td valign="top">950922</td><td valign="top">阶段4检测，检查RESPONSE_BODY是否符合特征</td></tr></tbody></table><div><br></div></td></tr><tr><td>&nbsp;modsecurity_crs_47_common_exceptions.conf</td><td>&nbsp;3条规则<br><table border="1" cellpadding="2" cellspacing="0" width="100%"><tbody><tr><td valign="top">981021</td><td valign="top">阶段2检测，Apache internal dummy connection<br></td></tr><tr><td valign="top">981022</td><td valign="top">阶段2检测，Adobe Flash Player异常<br></td></tr><tr><td valign="top">981020</td><td valign="top">阶段2检测，Apache SSL pinger异常</td></tr></tbody></table><div><br></div></td></tr><tr><td>&nbsp;modsecurity_crs_49_inbound_blocking.conf</td><td>&nbsp;2条规则<br><table border="1" cellpadding="2" cellspacing="0" width="100%"><tbody><tr><td valign="top">981175</td><td valign="top"><div>阶段2</div><div>anomaly_score_blocking=on<br>
anomaly_score&gt;0</div><div>RESOURCE:OSVDB_VULNERABLE&gt;1</div></td></tr><tr><td valign="top">981176</td><td valign="top">阶段2<br>
anomaly_score_blocking=on<br>
anomaly_score&gt;0<br>
anomaly_score&gt;inbound_anomaly_score_level</td></tr></tbody></table><div><br></div></td></tr>
<tr><td>&nbsp;modsecurity_crs_50_outbound.conf</td><td>&nbsp;29条规则<br>
检测response_body中的错误信息，警告信息，列目录信息<br>
RESPONSE_STATUS 5xx错误</td></tr>
<tr><td>&nbsp;modsecurity_crs_59_outbound_blocking.conf</td><td>&nbsp;1条规则<br><table border="1" cellpadding="2" cellspacing="0" width="100%"><tbody><tr><td valign="top">981200</td><td valign="top">阶段4<br>
anomaly_score_blocking=on<br>
outbound_anomaly_score&gt;outbound_anomaly_score_level</td></tr></tbody></table><div><br></div></td></tr>
<tr><td>&nbsp;modsecurity_crs_60_correlation.conf</td><td>&nbsp;5条规则<br>
相关性检测<br></td></tr>
<tr><td>modsecurity_crs_10_setup.conf</td><td>CRS规则集配置<br>
21条SecAction<br><table border="1" cellpadding="2" cellspacing="0" width="100%"><tbody><tr><td valign="top">900001</td><td valign="top">协作检测模式变量设置，安全级别的分数设置<br>
阶段1<br>
&nbsp;setvar:tx.critical_anomaly_score=5, \<br>
&nbsp; setvar:tx.error_anomaly_score=4, \<br>
&nbsp; setvar:tx.warning_anomaly_score=3, \<br>
&nbsp; setvar:tx.notice_anomaly_score=2, \<br><br></td></tr><tr><td valign="top">900002</td><td valign="top"><div>协作检测模式变量设置</div><div>阶段1 &nbsp;</div><div>setvar:tx.<b><font color="#BC0058">anomaly_score</font></b>=0, \<br>
&nbsp; setvar:tx.sql_injection_score=0, \<br>
&nbsp; setvar:tx.xss_score=0, \<br>
&nbsp; setvar:tx.inbound_anomaly_score=0, \<br>
&nbsp; setvar:tx.outbound_anomaly_score=0, \</div><div><br></div><div><br></div></td></tr><tr><td valign="top">900003</td><td valign="top"><div>协作检测模式变量设置</div><div>阶段1&nbsp;</div><div>setvar:<b><font color="#E30000">tx.inbound_anomaly_score_level</font></b>=5, \<br>
&nbsp; setvar:<b><font color="#E30000">tx.outbound_anomaly_score_level</font></b>=4, \</div></td></tr><tr><td valign="top">900004</td><td valign="top"><div>协作检测模式Collaborative Detection变量设置</div><div>阶段1</div><div>setvar:tx.<font color="#BC0058"><b>anomaly_score_blocking</b></font>=on</div><div><br></div><div>当开启开选项后，在</div><div>modsecurity_crs_49_inbound_blocking.conf检测 Inbound anomaly score</div><div>modsecurity_crs_59_outbound_blocking.conf检测Outbound anomaly score</div></td></tr><tr><td valign="top">900005</td><td valign="top">回归测试模式Regression Testing Mode变量设置<br>
阶段1<br>
ctl:ruleEngine=DetectionOnly,<br>
&nbsp;setvar:tx.regression_testing=1<br><br></td></tr><tr><td valign="top">900006</td><td valign="top">HTTP策略相关变量设置<br>
阶段1<br>
在modsecurity_common_23_request_limits.conf使用<br>
setvar:tx.max_num_args=255,</td></tr><tr><td valign="top">900007</td><td valign="top"><div>HTTP策略相关变量设置<br>
阶段1</div><div>在modsecurity_common_23_request_limits.conf使用</div><div>setvar:tx.arg_name_length=100</div></td></tr><tr><td valign="top">900008</td><td valign="top"><div>HTTP策略相关变量设置<br>
阶段1</div><div>在modsecurity_common_23_request_limits.conf使用</div><div>setvar:tx.arg_length=400</div></td></tr><tr><td valign="top">900009</td><td valign="top"><div>HTTP策略相关变量设置<br>
阶段1</div><div>在modsecurity_common_23_request_limits.conf使用</div><div>setvar:tx.total_arg_length=64000,</div></td></tr><tr><td valign="top">900010</td><td valign="top"><div>HTTP策略相关变量设置<br>
阶段1</div><div>在modsecurity_common_23_request_limits.conf使用</div><div>setvar:tx.max_file_size=1048576</div></td></tr><tr><td valign="top">900011</td><td valign="top"><div>HTTP策略相关变量设置<br>
阶段1</div><div>在modsecurity_common_23_request_limits.conf使用</div><div>&nbsp;setvar:tx.combined_file_sizes=1048576,&nbsp;</div></td></tr><tr><td valign="top">900012</td><td valign="top"><div>HTTP策略相关变量设置</div><div>阶段1</div><div>在modsecurity_crs_30_http_policy.conf使用</div><div>&nbsp; setvar:'tx.allowed_methods=GET HEAD POST OPTIONS', \<br>
&nbsp; setvar:'tx.allowed_request_content_type=application/x-www-form-urlencoded|multipart/form-data|text/xml|application/xml|application/x-amf|application/json', \<br>
&nbsp; setvar:'tx.allowed_http_versions=HTTP/0.9 HTTP/1.0 HTTP/1.1', \<br>
&nbsp; setvar:'tx.restricted_extensions=.asa/ .asax/ .ascx/ .axd/ .backup/ .bak/ .bat/ .cdx/ .cer/ .cfg/ .cmd/ .com/ .config/ .conf/ .cs/ .csproj/ .csr/ .dat/ .db/ .dbf/ .dll/ .dos/ .htr/ .htw/ .ida/ .idc/ .idq/ .inc/ .ini/ .key/ .licx/ .lnk/ .log/ .mdb/ .old/ .pass/ .pdb/ .pol/ .printer/ .pwd/ .resources/ .resx/ .sql/ .sys/ .vb/ .vbs/ .vbproj/ .vsdisco/ .webinfo/ .xsd/ .xsx/', \<br>
&nbsp; setvar:'tx.restricted_headers=/Proxy-Connection/ /Lock-Token/ /Content-Range/ /Translate/ /via/ /if/', \</div></td></tr><tr><td valign="top">900013</td><td valign="top">CSP设置<br>
阶段1<br>
&nbsp;setvar:tx.csp_report_only=1, \<br>
&nbsp; setvar:tx.csp_report_uri=/csp_violation_report, \<br>
&nbsp; setenv:'csp_policy=allow \'self\'; img-src *.yoursite.com; media-src *.yoursite.com; style-src *.yoursite.com; frame-ancestors *.yoursite.com; script-src *.yoursite.com; report-uri %{tx.csp_report_uri}', \</td></tr><tr><td valign="top">900014</td><td valign="top">暴力破解设置<br>
阶段1<br>
&nbsp; setvar:'tx.brute_force_protected_urls=#/login.jsp# #/partner_login.php#', \<br>
&nbsp; setvar:'tx.brute_force_burst_time_slice=60', \<br>
&nbsp; setvar:'tx.brute_force_counter_threshold=10', \<br>
&nbsp; setvar:'tx.brute_force_block_timeout=300', \<br><br></td></tr><tr><td valign="top">900015</td><td valign="top">DoS保护设置<br>
阶段1<br>
&nbsp; setvar:'tx.dos_burst_time_slice=60', \<br>
&nbsp; setvar:'tx.dos_counter_threshold=100', \<br>
&nbsp; setvar:'tx.dos_block_timeout=600', \</td></tr><tr><td valign="top">900016</td><td valign="top">UTF-8检测设置<br>
阶段1<br>
&nbsp; setvar:tx.crs_validate_utf8_encoding=1, \</td></tr><tr><td valign="top">900017</td><td valign="top">是否解析XML请求体设置<br>
阶段1</td></tr><tr><td valign="top">900018</td><td valign="top">&nbsp;Global and IP Collections<br>
阶段1<br>
QUEST_HEADERS:User-Agent "^(.*)$" \<br>
&nbsp;setvar:tx.ua_hash=%{matched_var}, \</td></tr><tr><td valign="top">900019</td><td valign="top">Global and IP Collections<br>
阶段1<br>
REQUEST_HEADERS:x-forwarded-for "^\b(\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3})\b"<br>
&nbsp;setvar:tx.real_ip=%{tx.1},</td></tr><tr><td valign="top">900020</td><td valign="top">Global and IP Collections<br>
阶段1<br>
&amp;TX:REAL_IP "!@eq 0"<br>
&nbsp;initcol:global=global, \<br>
&nbsp; initcol:ip=%{tx.real_ip}_%{tx.ua_hash}, \</td></tr><tr><td valign="top">900021</td><td valign="top">Global and IP Collections<br>
阶段1<br>
&amp;TX:REAL_IP "@eq 0"<br>
&nbsp;initcol:global=global, \<br>
&nbsp; initcol:ip=%{remote_addr}_%{tx.ua_hash}, \<br>
&nbsp; setvar:tx.real_ip=%{remote_addr}, \</td></tr></tbody></table><div><br></div></td></tr></tbody></table>
&nbsp; &nbsp;</div><div style="line-height: 28px; font-size: 16px; text-align: left;"><br></div><div style="line-height: 28px; font-size: 16px; text-align: left;"><br></div><div style="line-height: 28px; text-align: left; font-size: 32px;">2. slr规则集</div><div style="line-height: 28px; font-size: 16px; text-align: left;"><div>注1：<span style="font-size: medium;">数据data文件皆为有漏洞的文件路径</span></div><div><font size="3">注2: 检测方法是先检查当前请求的文件路径是否出现在data文件中，若出现再进行下一步测试，否则跳过该规则集的检测</font></div><table border="1" cellpadding="1" cellspacing="1" width="80%"><tbody><tr><td>modsecurity_crs_46_slr_et_xss_attacks.conf<br>
modsecurity_46_slr_et_xss.data</td><td>240条规则<br>
各种APP的XSS漏洞<br>
setvar:'tx.%{rule.id}-WEB_ATTACK/XSS-%{matched_var_name}=%{matched_var}'"<br>
其中有200条<br>
&nbsp;&amp;TX:'/XSS.*ARGS:id/'&nbsp;</td></tr><tr><td>modsecurity_crs_46_slr_et_joomla_attacks.conf<br>
modsecurity_46_slr_et_joomla.data</td><td>273条规则<br>
Joomla的漏洞防御&nbsp;</td></tr><tr><td>modsecurity_crs_46_slr_et_lfi_attacks.conf<br>
modsecurity_46_slr_et_lfi.data</td><td>192条规则<br>
各种APP的本地文件包含漏洞<br>
在modsecurity_crs_42_tight_security.conf<br><br>
setvar:'tx.%{rule.id}-OWASP_CRS/WEB_ATTACK/DIR_TRAVERSAL-%{matched_var_name}=%{matched_var}'<br><br>
其中有29条<br>
&amp;TX:'/DIR_TRAVERSAL.*ARGS:path/'&nbsp;</td></tr><tr><td>modsecurity_crs_46_slr_et_phpbb_attacks.conf<br>
modsecurity_46_slr_et_phpbb.data</td><td>26条规则<br>
PHPBB的漏洞防御</td></tr><tr><td>modsecurity_crs_46_slr_et_rfi_attacks.conf<br>
modsecurity_46_slr_et_rfi.data</td><td>589条规则<br>
各种APP的远程文件包含漏洞<br>
setvar:'tx.%{rule.id}-WEB_ATTACK/RFI-%{matched_var_name}=%{matched_var}'"<br><br>
其中有386条<br>
&amp;TX:'/RFI.*ARGS:pathForArdeaCore/'</td></tr><tr><td>modsecurity_crs_46_slr_et_sqli_attacks.conf<br>
modsecurity_46_slr_et_sqli.data</td><td>663条规则<br>
setvar:'tx.%{rule.id}-WEB_ATTACK/SQL_INJECTION-%{matched_var_name}=%{matched_var}'"<br>
触发后，<br>
tx.950001-WEB_ATTACK/SQL_INJECTION-ARGS:comments<br>
其中有603条<br>
&amp;TX:'/SQL_INJECTION.*ARGS:article_id/</td></tr><tr><td>modsecurity_crs_46_slr_et_wordpress_attacks.conf<br>
modsecurity_46_slr_et_wordpress.data</td><td>105条规则<br>
&nbsp;wordpress的漏洞防御</td></tr></tbody></table><br></div><div style="line-height: 28px; text-align: left; font-size: 32px;">3. 可选规则集</div><div style="line-height: 28px; font-size: 16px; text-align: left;"><table border="1" cellpadding="2" cellspacing="0" width="100%"><tbody><tr><td valign="top">modsecurity_crs_10_ignore_static.conf</td><td valign="top">6条规则，静态文件不过WAF检测 (以下根据文件后缀名来检测，如果存在文件解析漏洞就死掉了）<br><table border="1" cellpadding="2" cellspacing="0" width="100%"><tbody><tr><td valign="top">900040</td><td valign="top">阶段2检测<br>
没有参数的GET/HEAD请求直接通过</td></tr><tr><td valign="top">900041</td><td valign="top"><div>阶段2检测<br>
没有参数的GET/HEAD请求直接通过，跳过下面检测</div></td></tr><tr><td valign="top">900042</td><td valign="top">阶段2检测<br>
REQUEST_FILENAME<br>
\.(?:(?:jpe?|pn)g|gif|ico)$<br><div>直接通过</div></td></tr><tr><td valign="top">900043</td><td valign="top"><div>阶段2检测<br>
REQUEST_FILENAME</div><div>\.(?:doc|pdf|txt|xls)$</div><div>直接通过</div></td></tr><tr><td valign="top">999005</td><td valign="top"><div>阶段2检测<br>
REQUEST_FILENAME</div><div>\.(?:(?:cs|j)s|html?)$</div><div>直接通过</div></td></tr><tr><td valign="top">999006</td><td valign="top"><div>阶段2检测<br>
REQUEST_FILENAME</div><div>\.(?:mp(?:e?g|3)|avi|flv|swf|wma)$</div><div>直接通过</div></td></tr></tbody></table><div><br></div></td></tr><tr><td valign="top">modsecurity_crs_11_avs_traffic.conf</td><td valign="top">一共三条规则，AVS (授权的漏洞扫描器)的ip白名单<br></td></tr><tr><td valign="top">modsecurity_crs_13_xml_enabler.conf</td><td valign="top">一条规则<br>
阶段1检测，当Conent-Type为text/xml，开启<br>
requestBodyProcessor=XML</td></tr><tr><td valign="top">modsecurity_crs_16_authentication_tracking.conf</td><td valign="top">一共2条规则<br>
阶段3检测，记录登陆成功与失败的请求</td></tr><tr><td valign="top">modsecurity_crs_16_session_hijacking.conf</td><td valign="top">一共14条规则<br>
会话劫持检测</td></tr><tr><td valign="top">modsecurity_crs_16_username_tracking.conf</td><td valign="top">一共3条规则<br>
阶段2检测，密码复杂度检测</td></tr><tr><td valign="top">modsecurity_crs_25_cc_known.conf</td><td valign="top">一共20条规则<br>
verifyCC， CreditCard验证</td></tr><tr><td valign="top">modsecurity_crs_42_comment_spam.conf<br>
modsecurity_42_comment_spam.data</td><td valign="top">一共9条规则<br>
垃圾评论检测</td></tr><tr><td valign="top">modsecurity_crs_43_csrf_protection.conf</td><td valign="top">一共3条规则，开启CSRF保护，使用<br>
与modsecurity_crs_16_session_hijacking.conf一起使用，使用内容注入动作append注入CSRF Token<br></td></tr><tr><td valign="top">modsecurity_crs_46_av_scanning.conf</td><td valign="top">一条规则<br>
使用外部脚本扫描病毒 <b><font color="#E30000">/bin/runAV</font></b></td></tr><tr><td valign="top">modsecurity_crs_47_skip_outbound_checks.conf</td><td valign="top">一条规则<br>
modsecurity_crs_10_ignore_static.conf的补充</td></tr><tr><td valign="top">modsecurity_crs_49_header_tagging.conf</td><td valign="top">两条规则<br><span style="font-family: monospace; white-space: pre; background-color: rgb(255, 255, 255);">将WAF规则命中情况配合Apache RequestHeader指令注入到请求头中，以供后续应用进一步处理</span></td></tr><tr><td valign="top">modsecurity_crs_55_application_defects.conf</td><td valign="top">27条规则<br>
(1)Content-Type头没有设置charset， HTML meta中没有设置charset<br>
(2)Content-Type, HTML meta中的charset没有设置为utf-8<br>
(3)Content-Type与HTML meta中的charset不一致<br>
(4)Set-Cookie Domain设置不严格<br>
(5)Set-Cookie httponly没有设置，及修正这个问题<br>
(6)Set-Cookie secure没有设置，及修正这个问题<br>
(7)Cache-Control响应头没有no-store<br>
(8)Content-Type响应头缺失或内容为空<br>
(9)X-XSS-Protection安全头，值为0<br>
(10)X-FRAME-OPTIONS安全头没有设置，或者值设置为allow<br>
(11)X-Content-Type-Options安全投没有设置，或者没有设置为nosniff<br>
(12)响应体中有潜在的XSS元字符 [\'\"\(\)\;&lt;&gt;#]</td></tr><tr><td valign="top">modsecurity_crs_55_marketing.conf</td><td valign="top">3条规则<br>
记录MSN/Google/Yahoo robot情况</td></tr></tbody></table><div><br></div></div><div style="line-height: 28px; text-align: left; font-size: 32px;">4.试验性规则</div><div style="line-height: 28px; font-size: 16px; text-align: left;"><table border="1" cellpadding="2" cellspacing="0" width="100%"><tbody><tr><td valign="top">modsecurity_crs_11_brute_force.conf</td><td valign="top">8条规则，防暴力破解规则</td></tr><tr><td valign="top">modsecurity_crs_11_dos_protection.conf<br></td><td valign="top">6条规则，防DoS攻击规则</td></tr><tr><td valign="top">modsecurity_crs_11_proxy_abuse.conf<br></td><td valign="top">1条规则，检测X-Forwarded-For是否是恶意代理IP，IP黑名单</td></tr><tr><td valign="top">modsecurity_crs_11_slow_dos_protection.conf<br></td><td valign="top">2条规则，Slow HTTP DoS攻击</td></tr><tr><td valign="top">modsecurity_crs_16_scanner_integration.conf<br></td><td valign="top">2条规则<br>
配合<br>
modsecurity_crs_40_appsensor_detection_point_2.0_setup.conf<br>
modsecurity_crs_40_appsensor_detection_point_3.0_end.conf<br>
使用&nbsp;<br>
(1) 对User-Agent: Arachni设置IP白名单<br>
(2) 调用<b>arachni_integration.lua</b> 调用arachni扫描器API进行检测</td></tr><tr><td valign="top">modsecurity_crs_25_cc_track_pan.conf<br></td><td valign="top">三条规则<br>
检测响应体credit card信息</td></tr><tr><td valign="top">modsecurity_crs_40_appsensor_detection_point_2.0_setup.conf<br></td><td valign="top">三条规则<br>
首先设置<br>
resource.min_pattern_threshold=50<br>
resource.min_traffic_threshold=100<br>
然后&nbsp;<br>
阶段2:Enforcement check&nbsp;<br>
阶段5:Profiling analysis<br><br></td></tr><tr><td valign="top">modsecurity_crs_40_appsensor_detection_point_2.1_request_exception.conf<br></td><td valign="top">调用脚本<br><b>appsensor_request_exception_enforce.lua</b><br>
enforce规则&nbsp;<br>
（1）请求方法<br>
HEAD GET POST PUT DELETE TRACE OPTIONS CONNECT<br>
RESOURCE.enforce_request_methods<br>
（2）参数个数<br>
RESOURCE.MinNumOfArgs<br>
RESOURCE.MaxNumOfArgs<br>
RESOURCE.enforce_num_of_args<br>
（3）参数名字<br>
RESOURCE.enforce_args_names<br>
（4）参数长度<br>
RESOURCE._length_min<br>
RESOURCE._length_max<br>
（5）参数字符<br>
RESOURCE.enforce_charclass_email
<div>RESOURCE.enforce_charclass_digits</div><div>RESOURCE.enforce_charclass_url</div><div>RESOURCE.enforce_charclass_path &nbsp;&nbsp;</div><div>RESOURCE.enforce_charclass_flag</div><div>RESOURCE.enforce_charclass_alphas</div><div>RESOURCE.enforce_charclass_alphanumeric</div><div>RESOURCE.enforce_charclass_safetext</div><div><br></div><b>appsensor_request_exception_profile.lua</b><br><br></td></tr><tr><td valign="top">modsecurity_crs_40_appsensor_detection_point_2.9_honeytrap.conf<br></td><td valign="top">使用隐藏参数设置蜜罐</td></tr><tr><td valign="top">modsecurity_crs_40_appsensor_detection_point_3.0_end.conf<br></td><td valign="top"><br></td></tr><tr><td valign="top">modsecurity_crs_40_http_parameter_pollution.conf<br></td><td valign="top">1条规则<br>
检测参数污染</td></tr><tr><td valign="top">modsecurity_crs_42_csp_enforcement.conf<br></td><td valign="top">4条规则<br>
CSP安全策略设置</td></tr><tr><td valign="top">modsecurity_crs_46_scanner_integration.conf<br></td><td valign="top">2条规则<br><br>
使用<br>
modsecurity_crs_40_appsensor_detection_point_2.0_setup.conf<br>
modsecurity_crs_40_appsensor_detection_point_3.0_end.conf&nbsp;<br>
来跟踪<br>
resource.xss_vulnerable_params<br>
resource.sqli_vulnerable_params</td></tr><tr><td valign="top">modsecurity_crs_48_bayes_analysis.conf<br></td><td valign="top"><a href="http://blog.spiderlabs.com/2012/09/web-application-defense-bayesian-attack-analysis.html">http://blog.spiderlabs.com/2012/09/web-application-defense-bayesian-attack-analysis.html</a><br><span style="font-family: monospace; white-space: pre; background-color: rgb(255, 255, 255);">使用外部脚本采取贝叶斯分析方法分析HTTP请求，区分正常与恶意请求</span><br>
bayes_check_spam.lua<br><br>
bayes_train_ham.lua (HAM=Non-malicious HTTP request)<br>
bayes_train_spam.lua(SPAM=HTTP Attack payloads)</td></tr><tr><td valign="top">modsecurity_crs_55_response_profiling.conf<br></td><td valign="top">11条规则<br>
使用<b>profile_page_scripts.lua</b>将http响应中的<br>
&lt;script&nbsp;<br>
&lt;iframe<br>
a href<br>
&lt;img<br>
替换为空</td></tr><tr><td valign="top">modsecurity_crs_56_pvi_checks.conf<br></td><td valign="top">2条规则<br>
使用<b>osvdb.lua</b>检测 REQUEST_FILENAME是否在osvdb漏洞库中<br><br></td></tr><tr><td valign="top">modsecurity_crs_61_ip_forensics.conf<br></td><td valign="top">4条规则<br>
使用<b>gather_ip_data.lua</b> 收集ip nslookup ,whois信息<br>
&nbsp;然后使用http://www.maxmind.com/app/geoip提供的IP库查询可疑IP GEO信息</td></tr></tbody></table><div><br></div></div><div style="line-height: 28px; font-size: 16px; text-align: left;"><br></div><div style="line-height: 28px; font-size: 16px; text-align: left;">参考：&nbsp;</div><div style="line-height: 28px; font-size: 16px; text-align: left;">https://github.com/SpiderLabs/owasp-modsecurity-crs</div><br></div>
</div>