[FloatValueNotEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/floats/FloatValueNotEqualsTest.java):

	@Test(expected=FailFastException.class)
	public void testFloatValueNotEqualsFailNoMessage() {
		float valueA = 0.123f;
		float valueB = 0.1234f;
		try
		{
			if(checker.isFloatValueNotEquals(this, valueA, valueB))
			{
				failer.failFloatValueNotEquals(this, "valueA", "valueB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testFloatValueNotEqualsFailMessage() {
		float valueA = 0.1234f;
		float valueB = 0.123f;
		try
		{
			if(checker.isFloatValueNotEquals(this, valueA, valueB))
			{
				failer.failFloatValueNotEquals(this, "valueA", "valueB", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testFloatValueNotEqualsNoFail() {
		float valueA = 0.1234f;
		float valueB = valueA;
		if(checker.isFloatValueNotEquals(this, valueA, valueB))
		{
			failer.failFloatValueNotEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the not-equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	@Test(expected=FailFastException.class)
	public void testFloatValueNotEqualsFailValues() {
		float valueA = 0.1234f;
		float valueB = -valueA;
		if(checker.isFloatValueNotEquals(this, valueA, valueB))
		{
			failer.failFloatValueNotEquals(this, "valueA", valueA, "valueB", valueB);
		}
		assertTrue("Expected valueA & valueB to pass the not-equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testFloatValueNotEqualsFailValuesAndMessage() {
		float valueA = -0.1234f;
		float valueB = -valueA;
		if(checker.isFloatValueNotEquals(this, valueA, valueB))
		{
			failer.failFloatValueNotEquals(this, "valueA", valueA, "valueB", valueB, "additional info");
		}
		assertTrue("Expected valueA & valueB to pass the not-equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
