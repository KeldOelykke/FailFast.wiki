[DoubleNotEqualsAlmostTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/doubles/DoubleNotEqualsAlmostTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testDoubleNotEqualsAlmostFailNoMessage() {
		double valueA = 0.123f;
		double valueB = 0.1241d;
		try
		{
			if(checker.isDoubleNotEqualsAlmost(this, valueA, valueB))
			{
				failer.failDoubleNotEqualsAlmost(this, "valueA", "valueB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testDoubleNotEqualsAlmostFailMessage() {
		double valueA = 0.1241d;
		double valueB = 0.123f;
		try
		{
			if(checker.isDoubleNotEqualsAlmost(this, valueA, valueB))
			{
				failer.failDoubleNotEqualsAlmost(this, "valueA", "valueB", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testDoubleNotEqualsAlmostNoFail() {
		double valueA = 0.123001d;
		double valueB = 0.123f;
		if(checker.isDoubleNotEqualsAlmost(this, valueA, valueB))
		{
			failer.failDoubleNotEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	


	// 4tf - method override cases
	
	@Test(expected=FailFastException.class)
	public void testDoubleNotEqualsAlmostOverrideFailNoMessage() {
		double valueA = 0.121d;
		double valueB = 0.12d;
		try
		{
			if(checker.isDoubleNotEqualsAlmost(this, valueA, valueB, 0.0001d))
			{
				failer.failDoubleNotEqualsAlmost(this, "valueA", "valueB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testDoubleNotEqualsAlmostOverrideFailMessage() {
		double valueA = 0.111d;
		double valueB = 0.1d;
		try
		{
			if(checker.isDoubleNotEqualsAlmost(this, valueA, valueB, 0.01d))
			{
				failer.failDoubleNotEqualsAlmost(this, "valueA", "valueB", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testDoubleNotEqualsAlmostOverrideNoFail() {
		double valueA = 0.1234f;
		double valueB = -0.123f;
		if(checker.isDoubleNotEqualsAlmost(this, valueA, valueB, 2d))
		{
			failer.failDoubleNotEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*DoubleNotEqualsAlmostTest.testDoubleNotEqualsAlmostFailNoMessage: Double 'valueA'(0.12300000339746475) is NOT equal and NOT almost equal to float 'valueB'(0.1241) - it is outside range [0.12298988039746135;0.12301012639746814].*

*DoubleNotEqualsAlmostTest.testDoubleNotEqualsAlmostOverrideFailMessage: Double 'valueA'(0.111) is NOT equal and NOT almost equal to float 'valueB'(0.1) - it is outside range [0.10099988900000001;0.121000111]. Extra info goes here.*

*DoubleNotEqualsAlmostTest.testDoubleNotEqualsAlmostFailMessage: Double 'valueA'(0.1241) is NOT equal and NOT almost equal to float 'valueB'(0.12300000339746475) - it is outside range [0.12408987590000001;0.12411012409999998]. Extra info goes here.*

*DoubleNotEqualsAlmostTest.testDoubleNotEqualsAlmostOverrideFailNoMessage: Double 'valueA'(0.121) is NOT equal and NOT almost equal to float 'valueB'(0.12) - it is outside range [0.12089987899999999;0.12110012099999999].*
