## Logging The Bucket Index
Adding the Bucket Index of the user to your normal Yii logs could be invaluable in determining if there is a commonality behind certain bugs or bad user experiences (or between very good conversion rates etc.) However, because there are so many options for logging, and everyone will need to handle it differently, I didn't want to bog down the extension with a variety of classes, traits or behaviors. 

Adding the bucket index to the logs is easily achieved by modifying your LogFilter, or by adding a new one if you don't have one currently.

A very basic filter that modifies the log to prepend the message with a [B#] indicator:
```php
class LogFilter extends CLogFilter
{
	/**
	 * Formats the log messages and prepends the message with the user's Bucket Index
	 */
	protected function format(&$logs)
	{
		$bucketID = Yii::app()->swivel->bucketIndex;

		foreach($logs as &$log)
	   	{
			$log[0] = "[B{$bucketID}] ".$log[0];
	    }
	}
}
```
Implementing the filter is as simple as adding `'filter'=>'LogFilter',` to the configuration for the log route.

I strongly recommend adding the bucket id to your Google Analytics layer as well. If you're using the Google Tag Manager, it's as simple as adding the index to your dataLayer and then creating a variable to capture that in the GTM.

## The SwivelLogger
I have included a class for capturing the swivel log calls and passing them through to the standard Yii Logger. If you do not wish to use it, simply override the getDefaultLogger() method.