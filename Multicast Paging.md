I think this is supported by everything newer then and including the 7910+SW, YMMV.  I've ended up using two PHP scripts and the PAMI library.  The push2phone.php function isn't mine, and I'm unsure who to give credit for it.  

The main script requires [PAMI](http://marcelog.github.io/PAMI/) as it retrieves the IP addresses of the phones from the Asterisk server via AMI.  When called it will retrieve the IP's of all the phones currently registered, checks if their on the phone then sends them a XML message to start listening to multicast RTP.  

You can improve the speed for large page groups by using push2phone.php.  Replace

~~~~~~
  echo $pusher->push2phone($ip)
~~~~~~

with

~~~~~~
  exec("php push2phone.php {$ip} \"{$uri}\" {$uid} {$pwd} > /dev/null &")
~~~~~~

This will shell off a php process and background it, moving on to the next phone while the new process waits for a responce.  Paging a dozen sets on a dual core PC with 4gb of RAM only takes 0.2s.

One big caveat I didn't think of so I'll put it up here at the top.  If your PBX is multi-homed make sure you add routing for multicast to go out the interface your phones are connected to, eg.

route add -net 239.0.0.0/8 dev eth0.2
****
####paging.php####

~~~~~~
#!/usr/bin/php
<?php
declare(ticks=1);
require('log4php/Logger.php');
require("PAMI-1.72.phar");
use PAMI\Client\Impl\ClientImpl as PamiClient;
use PAMI\Message\Event\EventMessage;
//use PAMI\Message\Event\UnknownEvent;
use PAMI\Message\Action\ActionMessage;
use PAMI\Listener\IEventListener;


date_default_timezone_set('UTC');

$running = true;
// Uid/Pwd Verified against AuthenticationURL (cnf.xml), URL is queryied using Basic Authentication and should return the string 'AUTHORIZED'
$uid = "cisco";
$pwd = "cisco";
$device_array = array();
$uri = "RTPRx:Stop";

if (isset($argv[1])) {
    if (strtolower($argv[1]) == "start") {
        $uri = "RTPMRx:239.0.0.1:21000:100";
    }
}

if (isset($argv[2])) {
       	$device_array = explode(",", $argv[2]);
}

$pamiClientOptions = array(
    'log4php.properties' => 'log4php.properties',
    'host' => '127.0.0.1',
    'scheme' => 'tcp://',
    'port' => 5038,
    'username' => 'admin',
    #'secret' => '<password>',
    'secret' => 'secret',
    'connect_timeout' => 10000,
    'read_timeout' => 10000
);

class SCCPShowDevicesEvent extends EventMessage
{
	/*public function getDeviceMac() {
		$this->getKey['mac'];
	}*/
	public function getAddress() {
		$this->getKey['address'];
	}
}

class SCCPShowDevicesAction extends ActionMessage
{
	public function __construct()
	{
		parent::__construct('SCCPShowDevices');
	}
}

class Pusher
{
	private $uri;
	private $uid;
	private $pwd;
	
	function Pusher($uri, $uid, $pwd) {
		$this->uri = $uri;
		$this->uid = $uid;
		$this->pwd = $pwd;
	}

	function push2phone($ip)
	{
		$response = "";
		$auth = base64_encode($this->uid.":".$this->pwd);
		$xml = "<CiscoIPPhoneExecute><ExecuteItem Priority=\"0\" URL=\"".$this->uri."\"/></CiscoIPPhoneExecute>";
		$xml = "XML=".urlencode($xml);

		$post = "POST /CGI/Execute HTTP/1.0\r\n";
		$post .= "Host: $ip\r\n";
		$post .= "Authorization: Basic $auth\r\n";
		$post .= "Connection: close\r\n";
		$post .= "Content-Type: application/x-www-form-urlencoded\r\n";
		$post .= "Content-Length: ".strlen($xml)."\r\n\r\n";

		$fp = fsockopen ( $ip, 80, $errno, $errstr, 30);
		if(!$fp) {
			echo "$errstr ($errno)<br>\n"; 
		} else {
			fputs($fp, $post.$xml);
			flush();
			while (!feof($fp))
			{
				$response .= fgets($fp, 128);
				// parse response, throw exception
				flush();
			}
		}
		return $response;
	}
}

$EventBuffer = array();

try {
	$pamiClient = new PamiClient($pamiClientOptions);

	// Open the connection
	$pamiClient->open();

	// Setup a event listener
	$pamiClient->registerEventListener(function (EventMessage $event) {
		// If it's a device entry push it to the buffer
		var_dump($event);
		
		if ($event->getName() == "SCCPDeviceEntry") {
			echo "SCCPDeviceEntry\n";
			
			global $EventBuffer;
			array_push($EventBuffer, $event);
		}

		// If table end break out of the main loop
		if ($event->getName() == "TableEnd") {
			echo "SCCPDeviceEntry\n";
			global $running;
			$running = false;
		}
	});

	// Send a SCCPShowDevices action via AMI
	$result = $pamiClient->send(new SCCPShowDevicesAction());

	// Main Loop - Wait for Message to Finish (Max 1 min)
	$time = time();
	while($running && ((time() - $time) < 1)) {
		usleep(100000); // 100ms delay
		$pamiClient->process();
	}
	$pamiClient->close();

	// create a new Pusher
	$pusher = new Pusher($uri, $uid, $pwd);

	// Walk the returned events
	foreach($result->getEvents() as $event) {
		if ($event->getKey('event') == "SCCPDeviceEntry") {
			$devicename = $event->getKey('mac');
			$connection = $event->getKey('address');
			/* check if we set a device_array, and only push to those devices */
			if ($connection != "--" && $event->getKey('act') == "No") && (count($device_array) == 0 || in_array($devicename, $device_array))) {
				// split the connection into ip/port parts
				$ip = substr($connection, 0, strrpos($connection, ":", 1));
				$port = substr(strrchr($connection, ":"), 1);
				
				// Handle IPv4-Mapped IPv6 Address
				if (strpos($ip, "::ffff:")) {
					$ip = substr($ip, 8, -1);
				}
				
				// check if result is a valid IP-Address
				if (!filter_var($ip, FILTER_VALIDATE_IP, NULL) === false) {
					echo 'SCCPDeviceEntry name: ' . $devicename . ', ip:' . $ip . "\n";
					echo $pusher->push2phone($ip);
				}
			}
		}
	}
} catch (Exception $e) {
	print "Exception: " . $e->getMessage();
}
exit(0);

?>

~~~~~~

####push2phone.php####

~~~~~~
#!/usr/bin/php
<?php

if (isset($argv[4])) {
    echo push2phone($argv[1], $argv[2], $argv[3], $argv[4]);
}
else die("Usage: push2phone <ip> <URI> <username> <password>");

function push2phone($ip, $uri, $uid, $pwd)
{
    $response = "";
    $auth = base64_encode($uid.":".$pwd);
    $xml = "<CiscoIPPhoneExecute><ExecuteItem Priority=\"0\" URL=\"".$uri."\"/></CiscoIPPhoneExecute>";
    $xml = "XML=".urlencode($xml);

    $post = "POST /CGI/Execute HTTP/1.0\r\n";
    $post .= "Host: $ip\r\n";
    $post .= "Authorization: Basic $auth\r\n";
    $post .= "Connection: close\r\n";
    $post .= "Content-Type: application/x-www-form-urlencoded\r\n";
    $post .= "Content-Length: ".strlen($xml)."\r\n\r\n";

    $fp = fsockopen ( $ip, 80, $errno, $errstr, 30);
    if(!$fp){ echo "$errstr ($errno)<br>\n"; }
    else
    {
        fputs($fp, $post.$xml);
        flush();
        while (!feof($fp))
        {
            $response .= fgets($fp, 128);
            flush();
        }
    }

    return $response;
}
?>
~~~~~~

I've placed my scripts in /var/lib/asterisk/scripts but you can put them wherever :)  

I've found on my systems that you need to be root to push the XML commands to the phones.  I've edited the /etc/sudoers file, adding the line

~~~~~~
asterisk ALL = NOPASSWD: /path/to/paging.php
~~~~~~

You can then call the script through sudo in your dial plan.  I'm sure there's better way to do it but here's a simple dial plan example that also uses the console channel for overhead paging.

~~~~~~
[multicast-paging]
exten => 400,1,Answer()
exten => 400,n,System(sudo /var/lib/asterisk/scripts/paging.php start)
exten => 400,n,NoOp(${SYSTEMSTATUS})
exten => 400,n,Page(console/dsp&MulticastRTP/basic/239.0.0.1:21000)
exten => h,1,System(sudo /var/lib/asterisk/scripts/paging.php)
~~~~~~
