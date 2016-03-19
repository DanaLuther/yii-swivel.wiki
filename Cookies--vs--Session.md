I've built out the guest user bucket index to store the bucket index at the Session level, rather than in a long term cookie. If you'd rather use a cookie and set it up so that it has a longer duration than a single session, simply override the `checkAndApplyIndex()` method as follows (or feel free to implement your own solution!):
```php
	protected function checkAndApplyIndex()
	{
		if ( array_key_exists( $this->cookieName, Yii::app()->request->cookies ))
		{
			return $cookies[$this->cookieName]->value;
		}
		$defaultValue =  $this->defaultBucketGenerator();
		Yii::app()->request->cookies->add(
			$this->cookieName,
			new CHttpCookie( $this->cookieName , $defaultValue , [
				'domain'=>Yii::app()->request->hostInfo,
				'expire'=>0 // replace with your desired duration
			] )
		);
		return $defaultValue;
	}
```

As with the logger, since there are so many ways that this could be handled, I didn't want to bog down the core with all the possible options - K.I.S.S. Everything should be either configurable or easily overridden so that anyone can customize it as they need.

**NOTE:** If you want to get the current user's bucket index value, simply access `Yii::app()->swivel->bucketIndex`