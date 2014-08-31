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
				failer.failFloatValueEqualsAlmost(this, "valueA", "valueB", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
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


	@Test(expected=FailFastException.class)
	public void testFloatValueEqualsAlmostFailValuesAndNoMessage() {
		float valueA = 0.123f;
		float valueB = valueA;
		try
		{
			if(checker.isFloatValueEqualsAlmost(this, valueA, valueB))
			{
				failer.failFloatValueEqualsAlmost(this, "valueA", valueA, "valueB", valueB);
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testFloatValueEqualsAlmostFailValuesAndMessage() {
		float valueA = 0.1234f;
		float valueB = valueA;
		try
		{
			if(checker.isFloatValueEqualsAlmost(this, valueA, valueB))
			{
				failer.failFloatValueEqualsAlmost(this, "valueA", valueA, "valueB", valueB, "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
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
				failer.failFloatValueEqualsAlmost(this, "valueA", "valueB", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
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
				failer.failFloatValueEqualsAlmost(this, "valueA", "valueB", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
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
				failer.failFloatValueEqualsAlmost(this, "valueA", "valueB", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}