# Abstract
Having an internal corporate directory can be very useful, there is [a guide](https://github.com/chan-sccp/chan-sccp/wiki/Creating-a-custom-phone-book) to help you create yours. But the major problem of the directories in general is that it can quickly become out-of-date especially when you often change your SCCP configuration. If you are already using realtime database or another database system to store your configuration, you will probably interested in [this guide](https://github.com/chan-sccp/chan-sccp/wiki/Getting-phone-book-from-mysql-database).

For others, not using database, and not wanting to edit the XML directory each time they change an extension, there is a solution. A PHP script car generate your XML directory from your SCCP config.

# Principle
You will need your HTTP server working, with PHP and _php-simplexml_ package. This server has to be reachable by your phones.

You will also need to point your phone's XML config files to this PHP script with the help of the `<directoryURL>` tag.

In basic use, you will have to copy your _sccp.conf_ file to a reachable location for your HTTP server, like `/var/www/html`, you should be careful and make sure sensitive files are not readable by anybody.

# Script
```php
<?php
/**
 * Written by Diederik De Groot, in July 2020
 * Tested and corrected by @DarkPonay
 */

// please update/change this line to make sure it's pointing at your sccp.conf file
$inidata = parse_ast_conf("/etc/asterisk/sccp.conf");

/**
 * Extended ini parser to support asterisk conf files
 * Which includes support for asterisk templated blocks and #includes
 */
function parse_ast_conf($filename)
{
    $str = file_get_contents($filename);
    if(empty($str)) return false;
    if (preg_match_all("/#include (.*)/", $str, $includes)) {
        foreach($includes[1] as $include) {
            $str .= file_get_contents($include);
        }
    }

    $lines = explode("\n", $str);
    $ret = Array();
    $inside_section = false;

    foreach($lines as $line) {
        $line = trim($line);

        if(!$line || $line[0] == "#" || $line[0] == ";") continue;

        if($line[0] == "[" && $endIdx = strpos($line, "]")){
            $inside_section = substr($line, 1, $endIdx-1);
            continue;
        }

        if(!strpos($line, '=')) continue;

        $tmp = explode("=", $line, 2);
        if($inside_section) {
            $key = rtrim($tmp[0]);
            $value = ltrim($tmp[1]);

            if(preg_match("/^\".*\"$/", $value) || preg_match("/^'.*'$/", $value)) {
                $value = mb_substr($value, 1, mb_strlen($value) - 2);
            }

            if(preg_match("/^.*;.*$/", $value)) {
                $tmp1 = explode(";", $value);
                $value = $tmp1[0];
            }

            if(preg_match("/^.*#.*$/", $value)) {
                $tmp1 = explode("#", $value);
                $value = $tmp1[0];
            }

            $t = preg_match("^\[(.*?)\]^", $key, $matches);
            if(!empty($matches) && isset($matches[0])) {
                $arr_name = preg_replace('#\[(.*?)\]#is', '', $key);
                if(!isset($ret[$inside_section][$arr_name]) || !is_array($ret[$inside_section][$arr_name])) {
                    $ret[$inside_section][$arr_name] = array();
                }
                if(isset($matches[1]) && !empty($matches[1])) {
                    $ret[$inside_section][$arr_name][$matches[1]] = $value;
                } else {
                    $ret[$inside_section][$arr_name][] = $value;
                }
            } else {
                $ret[$inside_section][trim($tmp[0])] = $value;
            }
        } else {
            $ret[trim($tmp[0])] = ltrim($tmp[1]);
        }

    }
    return $ret;
}

$count = count($inidata);
$xml = new SimpleXMLElement('<CiscoIPPhoneDirectory/>');
$title = $xml->addChild("Title", "Corporate Directory");
$prompt = $xml->addChild("Prompt", $count. " Records");
foreach($inidata as $section => $value) {
    if (!empty($value['cid_num'])) {
        $entry = $xml->addChild("DirectoryEntry");
        $name = $entry->addChild("Name", trim($value['cid_name']));
        $phone = $entry->addChild("Telephone", trim($value['cid_num']));
    }
}
Header('Content-type: text/xml');
print($xml->asXML());
?>
```
