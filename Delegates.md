`Delegates`, like variables which contain data, `contain functions`.

```C#
using UnityEngine;
using System.Collections;

public class DelegateScript : MonoBehaviour
{
	// Create a template for function, which has void return type and a parameter (int).
	delegate void MyDelegate(int num);
	MyDelegate myDelegate;
	
	void Start ()
	{
		myDelegate = PrintNum; // Subscribe (assign) to the delegate
		myDelegate(50);
		
		myDelegate = DoubleNum; // Subscribe (assign) to the delegate
		myDelegate(50);
	}
	
	void PrintNum(int num) // return void and a parameter.
	{
		print ("Print Num: " + num);
	}
	
	void DoubleNum(int num) // return void and a parameter.
	{
		print ("Double Num: " + num * 2);
	}
}
```

`Delegates` can multicast, which means `call several functions` at once.

```C#
using UnityEngine;
using System.Collections;

public class MulticastScript : MonoBehaviour
{
	// Create a template for function, which has void return type and no parameter.
	delegate void MultiDelegate();
	MultiDelegate myMultiDelegate;
	
	void Start ()
	{
		myMultiDelegate += PowerUp; // Subscribe (assign) to the delegate
		myMultiDelegate += TurnRed; // Subscribe (assign) to the delegate
		
		if(myMultiDelegate != null) // Can got error if call a delegate without subscribers.
		{
			myMultiDelegate();
		}
		
		// Always unsubscribe (unassign) whenever objects removed or disabled by
		// myMultiDelegate -= PowerUp;
		// myMultiDelegate -= TurnRed;
	}
	
	void PowerUp() // Return void and no parameter.
	{
		print ("Orb is powering up!");
	}
	
	void TurnRed() // Return void and no parameter.
	{
		renderer.material.color = Color.red;
	}
}
```

Credits: [Unity Learn](https://learn.unity.com) - [Delegates](https://learn.unity.com/tutorial/delegates)