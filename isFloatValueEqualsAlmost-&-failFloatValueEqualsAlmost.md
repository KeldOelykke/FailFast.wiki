[FloatValueEqualsAlmostTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/floats/FloatValueEqualsAlmostTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testFloatValueEqualsAlmostFailNoMessage() {
		float valueA = 0.123f;
		float valueB = valueA;
		try
		{
			if(checker.isFloatValueEqualsAlmost(this, valueA, valueB))
			{
				failer.failFloatValueEqualsAlmost(this, "valueA", "valueB");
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
	public void testFloatValueEqualsAlmostFailMessage() {
		float valueA = 0.1234f;
		float valueB = valueA;
		try
		{
			if(checker.isFloatValueEqualsAlmost(this, valueA, valueB))
			{
				failer.failFloatValueEqualsAlmost(this, "valueA", "valueB", "Extra info goes here");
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
	public void testFloatValueEqualsAlmostNoFail() {
		float valueA = 0.1241f;
		float valueB = 0.123f;
		if(checker.isFloatValueEqualsAlmost(this, valueA, valueB))
		{
			failer.failFloatValueEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	// 4th - method override cases
	
	@Test(expected=FailFastException.class)
	public void testFloatValueEqualsAlmostOverrideFailNoMessage() {
		float valueA = 0.121f;
		float valueB = 0.12f;
		try
		{
			if(checker.isFloatValueEqualsAlmost(this, valueA, valueB, 0.0011f))
			{
				failer.failFloatValueEqualsAlmost(this, "valueA", "valueB");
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
	public void testFloatValueEqualsAlmostOverrideFailMessage() {
		float valueA = 0.11f;
		float valueB = 0.1f;
		try
		{
			if(checker.isFloatValueEqualsAlmost(this, valueA, valueB, 0.011f))
			{
				failer.failFloatValueEqualsAlmost(this, "valueA", "valueB", "Extra info goes here");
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
	public void testFloatValueEqualsAlmostOverrideNoFail() {
		float valueA = 0.1234f;
		float valueB = -0.123f;
		if(checker.isFloatValueEqualsAlmost(this, valueA, valueB, 0.2f))
		{
			failer.failFloatValueEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testFloatValueEqualsAlmostOverrideNoFailTiny() {
		float valueA = (float) Math.pow(1, -10);
		float valueB = (float)(0.9 * Math.pow(1, -10));
		if(checker.isFloatValueEqualsAlmost(this, valueA, valueB, (float)(0.09 * Math.pow(1, -10))))
		{
			failer.failFloatValueEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testFloatValueEqualsAlmostOverrideFailTiny() {
		float valueA = (float) Math.pow(1, -10);
		float valueB = (float)(0.9 * Math.pow(1, -10));
		if(checker.isFloatValueEqualsAlmost(this, valueA, valueB, (float)(0.11 * Math.pow(1, -10))))
		{
			failer.failFloatValueEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testFloatValueEqualsAlmostOverrideNoFailHuge() {
		float valueA = (float) Math.pow(1, 10);
		float valueB = (float)(0.9 * Math.pow(1, 10));
		if(checker.isFloatValueEqualsAlmost(this, valueA, valueB, (float)(0.09 * Math.pow(1, 10))))
		{
			failer.failFloatValueEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testFloatValueEqualsAlmostOverrideFailHuge() {
		float valueA = (float) Math.pow(1, 10);
		float valueB = (float)(0.9 * Math.pow(1, 10));
		if(checker.isFloatValueEqualsAlmost(this, valueA, valueB, (float)(0.11 * Math.pow(1, 10))))
		{
			failer.failFloatValueEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	// 5th - corner cases
	
	@Test(expected=FailFastException.class)
	public void testFloatValueEqualsAlmostFailZeroVsZero() {
		float valueA = 0f;
		float valueB = valueA;
		try
		{
			if(checker.isFloatValueEqualsAlmost(this, valueA, valueB))
			{
				failer.failFloatValueEqualsAlmost(this, "valueA", "valueB");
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
	public void testFloatValueEqualsAlmostFailAlmostZeroVsZero() {
		float valueA = 0.00001f;
		float valueB = 0f;
		try
		{
			if(checker.isFloatValueEqualsAlmost(this, valueA, valueB))
			{
				failer.failFloatValueEqualsAlmost(this, "valueA", "valueB", "Extra info goes here");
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
	public void testFloatValueEqualsAlmostFailMinusAlmostZeroVsZero() {
		float valueA = -0.00001f;
		float valueB = 0f;
		try
		{
			if(checker.isFloatValueEqualsAlmost(this, valueA, valueB))
			{
				failer.failFloatValueEqualsAlmost(this, "valueA", "valueB", "Extra info goes here");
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

*FloatValueEqualsAlmostTest.testFloatValueEqualsAlmostOverrideFailMessage: float 'valueA'(0.11) is equal or almost equal to float 'valueB'(0.1) - it is within range [0.09899989;0.1210001]. Extra info goes here.*

*FloatValueEqualsAlmostTest.testFloatValueEqualsAlmostFailMessage: float 'valueA'(0.1234) is equal or almost equal to float 'valueB'(0.1234) - it is within range [0.12338988;0.12341012]. Extra info goes here.*

*FloatValueEqualsAlmostTest.testFloatValueEqualsAlmostFailZeroVsZero: float 'valueA'(0.0) is equal or almost equal to float 'valueB'(0.0) - it is within range [-1.0E-5;1.0E-5].*

*FloatValueEqualsAlmostTest.testFloatValueEqualsAlmostFailMinusAlmostZeroVsZero: float 'valueA'(-1.0E-5) is equal or almost equal to float 'valueB'(0.0) - it is within range [-2.0000009E-5;1.0004442E-11]. Extra info goes here.*

*FloatValueEqualsAlmostTest.testFloatValueEqualsAlmostOverrideFailNoMessage: float 'valueA'(0.121) is equal or almost equal to float 'valueB'(0.12) - it is within range [0.119899884;0.122100115].*

*FloatValueEqualsAlmostTest.testFloatValueEqualsAlmostFailNoMessage: float 'valueA'(0.123) is equal or almost equal to float 'valueB'(0.123) - it is within range [0.12298988;0.12301012].*

*FloatValueEqualsAlmostTest.testFloatValueEqualsAlmostFailAlmostZeroVsZero: float 'valueA'(1.0E-5) is equal or almost equal to float 'valueB'(0.0) - it is within range [-1.0004442E-11;2.0000009E-5]. Extra info goes here.*