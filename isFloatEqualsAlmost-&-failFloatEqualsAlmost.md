[FloatEqualsAlmostTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/floats/FloatEqualsAlmostTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testFloatEqualsAlmostFailNoMessage() {
		float valueA = 0.123f;
		float valueB = valueA;
		try
		{
			if(checker.isFloatEqualsAlmost(this, valueA, valueB))
			{
				failer.failFloatEqualsAlmost(this, "valueA", "valueB");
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
	public void testFloatEqualsAlmostFailMessage() {
		float valueA = 0.1234f;
		float valueB = valueA;
		try
		{
			if(checker.isFloatEqualsAlmost(this, valueA, valueB))
			{
				failer.failFloatEqualsAlmost(this, "valueA", "valueB", "Extra info goes here");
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
	public void testFloatEqualsAlmostNoFail() {
		float valueA = 0.1241f;
		float valueB = 0.123f;
		if(checker.isFloatEqualsAlmost(this, valueA, valueB))
		{
			failer.failFloatEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	// 4th - method override cases
	
	@Test(expected=FailFastException.class)
	public void testFloatEqualsAlmostOverrideFailNoMessage() {
		float valueA = 0.121f;
		float valueB = 0.12f;
		try
		{
			if(checker.isFloatEqualsAlmost(this, valueA, valueB, 0.0011f))
			{
				failer.failFloatEqualsAlmost(this, "valueA", "valueB");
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
	public void testFloatEqualsAlmostOverrideFailMessage() {
		float valueA = 0.11f;
		float valueB = 0.1f;
		try
		{
			if(checker.isFloatEqualsAlmost(this, valueA, valueB, 0.011f))
			{
				failer.failFloatEqualsAlmost(this, "valueA", "valueB", "Extra info goes here");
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
	public void testFloatEqualsAlmostOverrideNoFail() {
		float valueA = 0.1234f;
		float valueB = -0.123f;
		if(checker.isFloatEqualsAlmost(this, valueA, valueB, 0.2f))
		{
			failer.failFloatEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testFloatEqualsAlmostOverrideNoFailTiny() {
		float valueA = (float) Math.pow(1, -10);
		float valueB = (float)(0.9 * Math.pow(1, -10));
		if(checker.isFloatEqualsAlmost(this, valueA, valueB, (float)(0.09 * Math.pow(1, -10))))
		{
			failer.failFloatEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testFloatEqualsAlmostOverrideFailTiny() {
		float valueA = (float) Math.pow(1, -10);
		float valueB = (float)(0.9 * Math.pow(1, -10));
		if(checker.isFloatEqualsAlmost(this, valueA, valueB, (float)(0.11 * Math.pow(1, -10))))
		{
			failer.failFloatEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testFloatEqualsAlmostOverrideNoFailHuge() {
		float valueA = (float) Math.pow(1, 10);
		float valueB = (float)(0.9 * Math.pow(1, 10));
		if(checker.isFloatEqualsAlmost(this, valueA, valueB, (float)(0.09 * Math.pow(1, 10))))
		{
			failer.failFloatEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testFloatEqualsAlmostOverrideFailHuge() {
		float valueA = (float) Math.pow(1, 10);
		float valueB = (float)(0.9 * Math.pow(1, 10));
		if(checker.isFloatEqualsAlmost(this, valueA, valueB, (float)(0.11 * Math.pow(1, 10))))
		{
			failer.failFloatEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	// 5th - corner cases
	
	@Test(expected=FailFastException.class)
	public void testFloatEqualsAlmostFailZeroVsZero() {
		float valueA = 0f;
		float valueB = valueA;
		try
		{
			if(checker.isFloatEqualsAlmost(this, valueA, valueB))
			{
				failer.failFloatEqualsAlmost(this, "valueA", "valueB");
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
	public void testFloatEqualsAlmostFailAlmostZeroVsZero() {
		float valueA = 0.00001f;
		float valueB = 0f;
		try
		{
			if(checker.isFloatEqualsAlmost(this, valueA, valueB))
			{
				failer.failFloatEqualsAlmost(this, "valueA", "valueB", "Extra info goes here");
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
	public void testFloatEqualsAlmostFailMinusAlmostZeroVsZero() {
		float valueA = -0.00001f;
		float valueB = 0f;
		try
		{
			if(checker.isFloatEqualsAlmost(this, valueA, valueB))
			{
				failer.failFloatEqualsAlmost(this, "valueA", "valueB", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}

***

*FloatEqualsAlmostTest.testFloatEqualsAlmostFailAlmostZeroVsZero: Float 'valueA'(1.0E-5) is equal or almost equal to Float 'valueB'(0.0) - it is within range [-1.0004442E-11;2.0000009E-5]. Extra info goes here.*

*FloatEqualsAlmostTest.testFloatEqualsAlmostOverrideFailMessage: Float 'valueA'(0.11) is equal or almost equal to Float 'valueB'(0.1) - it is within range [0.09899989;0.1210001]. Extra info goes here.*

*FloatEqualsAlmostTest.testFloatEqualsAlmostOverrideFailNoMessage: Float 'valueA'(0.121) is equal or almost equal to Float 'valueB'(0.12) - it is within range [0.119899884;0.122100115].*

*FloatEqualsAlmostTest.testFloatEqualsAlmostFailNoMessage: Float 'valueA'(0.123) is equal or almost equal to Float 'valueB'(0.123) - it is within range [0.12298988;0.12301012].*

*FloatEqualsAlmostTest.testFloatEqualsAlmostFailMinusAlmostZeroVsZero: Float 'valueA'(-1.0E-5) is equal or almost equal to Float 'valueB'(0.0) - it is within range [-2.0000009E-5;1.0004442E-11]. Extra info goes here.*

*FloatEqualsAlmostTest.testFloatEqualsAlmostFailMessage: Float 'valueA'(0.1234) is equal or almost equal to Float 'valueB'(0.1234) - it is within range [0.12338988;0.12341012]. Extra info goes here.*

*FloatEqualsAlmostTest.testFloatEqualsAlmostFailZeroVsZero: Float 'valueA'(0.0) is equal or almost equal to Float 'valueB'(0.0) - it is within range [-1.0E-5;1.0E-5].*
