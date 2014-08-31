[FloatValueNotEqualsAlmostTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/floats/FloatValueNotEqualsAlmostTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testFloatValueNotEqualsAlmostFailNoMessage() {
		float valueA = 0.123f;
		float valueB = 0.1241f;
		try
		{
			if(checker.isFloatValueNotEqualsAlmost(this, valueA, valueB))
			{
				failer.failFloatValueNotEqualsAlmost(this, "valueA", "valueB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testFloatValueNotEqualsAlmostFailMessage() {
		float valueA = 0.1241f;
		float valueB = 0.123f;
		try
		{
			if(checker.isFloatValueNotEqualsAlmost(this, valueA, valueB))
			{
				failer.failFloatValueNotEqualsAlmost(this, "valueA", "valueB", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testFloatValueNotEqualsAlmostNoFail() {
		float valueA = 0.123001f;
		float valueB = 0.123f;
		if(checker.isFloatValueNotEqualsAlmost(this, valueA, valueB))
		{
			failer.failFloatValueNotEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}



	// 4tf - method override cases
	
	@Test(expected=FailFastException.class)
	public void testFloatValueNotEqualsAlmostOverrideFailNoMessage() {
		float valueA = 0.121f;
		float valueB = 0.12f;
		try
		{
			if(checker.isFloatValueNotEqualsAlmost(this, valueA, valueB, 0.001f))
			{
				failer.failFloatValueNotEqualsAlmost(this, "valueA", "valueB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testFloatValueNotEqualsAlmostOverrideFailMessage() {
		float valueA = 0.111f;
		float valueB = 0.1f;
		try
		{
			if(checker.isFloatValueNotEqualsAlmost(this, valueA, valueB, 0.01f))
			{
				failer.failFloatValueNotEqualsAlmost(this, "valueA", "valueB", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testFloatValueNotEqualsAlmostOverrideNoFail() {
		float valueA = 0.1234f;
		float valueB = -0.123f;
		if(checker.isFloatValueNotEqualsAlmost(this, valueA, valueB, 2f))
		{
			failer.failFloatValueNotEqualsAlmost(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	@Test(expected=FailFastException.class)
	public void testFloatValueNotEqualsAlmostOverrideFailValuesNoMessage() {
		float valueA = 0.121f;
		float valueB = 0.12f;
		try
		{
			if(checker.isFloatValueNotEqualsAlmost(this, valueA, valueB, 0.0001f))
			{
				failer.failFloatValueNotEqualsAlmost(this, "valueA", valueA, "valueB", valueB);
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testFloatValueNotEqualsAlmostOverrideFailValuesMessage() {
		float valueA = 0.111f;
		float valueB = 0.1f;
		try
		{
			if(checker.isFloatValueNotEqualsAlmost(this, valueA, valueB, 0.01f))
			{
				failer.failFloatValueNotEqualsAlmost(this, "valueA", valueA, "valueB", valueB, "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}