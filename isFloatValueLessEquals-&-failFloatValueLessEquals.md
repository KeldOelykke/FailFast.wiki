[FloatValueLessEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/floats/FloatValueLessEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testFloatValueLessFailNoMessage() {
		float valueA = -0.123f;
		float valueB = 0.123f;
		try
		{
			if(checker.isFloatValueLessEquals(this, valueA, valueB))
			{
				failer.failFloatValueLessEquals(this, "valueA", "valueB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testFloatValueLessFailMessage() {
		float valueA = 0.123f;
		float valueB = 0.124f;
		try
		{
			if(checker.isFloatValueLessEquals(this, valueA, valueB))
			{
				failer.failFloatValueLessEquals(this, "valueA", "valueB", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testFloatValueEqualsFailNoMessage() {
		float valueA = 0.124f;
		float valueB = 0.124f;
		try
		{
			if(checker.isFloatValueLessEquals(this, valueA, valueB))
			{
				failer.failFloatValueLessEquals(this, "valueA", "valueB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testFloatValueEqualsFailMessage() {
		float valueA = -0.124f;
		float valueB = -0.124f;
		try
		{
			if(checker.isFloatValueLessEquals(this, valueA, valueB))
			{
				failer.failFloatValueLessEquals(this, "valueA", "valueB", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testFloatValueLessEqualsNoFail() {
		float valueA = 0.124f;
		float valueB = 0.123f;
		if(checker.isFloatValueLessEquals(this, valueA, valueB))
		{
			failer.failFloatValueLessEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}