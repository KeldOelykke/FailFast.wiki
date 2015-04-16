[FloatNotEqualsAlmostTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/floats/FloatNotEqualsAlmostTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testFloatNotEqualsAlmostFailNoMessage() {
		float valueA = 0.123f;
		float valueB = 0.1241f;
		try
		{
			if(checker.isFloatNotEqualsAlmost(this, valueA, valueB))
			{
				failer.failFloatNotEqualsAlmost(this, "valueA", "valueB");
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
	public void testFloatNotEqualsAlmostFailMessage() {
		float valueA = 0.1241f;
		float valueB = 0.123f;
		try
		{
			if(checker.isFloatNotEqualsAlmost(this, valueA, valueB))
			{
				failer.failFloatNotEqualsAlmost(this, "valueA", "valueB", "Extra info goes here");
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
	public void testFloatNotEqualsAlmostNoFail() {
		float valueA = 0.123001f;
		float valueB = 0.123f;
		if(checker.isFloatNotEqualsAlmost(this, valueA, valueB))
		{
			failer.failFloatNotEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	


	// 4tf - method override cases
	
	@Test(expected=FailFastException.class)
	public void testFloatNotEqualsAlmostOverrideFailNoMessage() {
		float valueA = 0.121f;
		float valueB = 0.12f;
		try
		{
			if(checker.isFloatNotEqualsAlmost(this, valueA, valueB, 0.0001f))
			{
				failer.failFloatNotEqualsAlmost(this, "valueA", "valueB");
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
	public void testFloatNotEqualsAlmostOverrideFailMessage() {
		float valueA = 0.111f;
		float valueB = 0.1f;
		try
		{
			if(checker.isFloatNotEqualsAlmost(this, valueA, valueB, 0.01f))
			{
				failer.failFloatNotEqualsAlmost(this, "valueA", "valueB", "Extra info goes here");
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
	public void testFloatNotEqualsAlmostOverrideNoFail() {
		float valueA = 0.1234f;
		float valueB = -0.123f;
		if(checker.isFloatNotEqualsAlmost(this, valueA, valueB, 2f))
		{
			failer.failFloatNotEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*FloatNotEqualsAlmostTest.testFloatNotEqualsAlmostOverrideFailMessage: Float 'valueA'(0.111) is NOT equal and NOT almost equal to float 'valueB'(0.1) - it is outside range [0.10099989;0.1210001]. Extra info goes here.*

*FloatNotEqualsAlmostTest.testFloatNotEqualsAlmostFailNoMessage: Float 'valueA'(0.123) is NOT equal and NOT almost equal to float 'valueB'(0.1241) - it is outside range [0.12298988;0.12301012].*

*FloatNotEqualsAlmostTest.testFloatNotEqualsAlmostOverrideFailNoMessage: Float 'valueA'(0.121) is NOT equal and NOT almost equal to float 'valueB'(0.12) - it is outside range [0.12089988;0.12110011].*

*FloatNotEqualsAlmostTest.testFloatNotEqualsAlmostFailMessage: Float 'valueA'(0.1241) is NOT equal and NOT almost equal to float 'valueB'(0.123) - it is outside range [0.124089874;0.12411012]. Extra info goes here.*