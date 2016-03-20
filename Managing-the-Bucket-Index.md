The SwivelComponent comes with a means of assigning a random bucket number to a user, but if you have an Authenticated User, you should be storing that bucket number with the user's data.  To access it via the component, you would simply set the component's `userBucketProperty` to a property or magic method on the CWebUser model. 

```php
 'swivel' => [ 
 	'class'=>'SwivelComponent' 
 	'userBucketProperty'=>'bucketIndex',
 ],
 'user' => [ 
 	'class'=>'WebUser' 
 ], 
```

```php
class WebUser extends CWebUser
{
	public function getBucketIndex()
	{
		return 1;
	}
}
```
Obviously, you won't want it to always return 1, but you can apply whatever logic you need within that method, or access the associated data from the user identity.

For example, a solution that checks the session for the bucket index set, and if not found, will generate a new one while attempting to load the stored index value for the user if they're not a guest user.

```php
class WebUser extends CWebUser
{
	public function getBucketIndex()
	{
		if(($bix=$this->getState('_bucketIndex'))!==null)
			return $bix;

		$bix = mt_rand(1,10);
		if ( !$this->isGuest && ( $user = $this->loadUser() ) )
		{
			$bix = $user->bucket_index;
		}
		$this->setState('_bucketIndex', $bix );
		return $bix;
	}

	public function loadUser()
	{
		// your method for loading your user data here
	}
}
```