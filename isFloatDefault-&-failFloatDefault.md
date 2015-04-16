[FloatDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/floats/FloatDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectDefaultFailNoMessage() {
		float valueA = 0f;
		try
		{
			if(checker.isFloatDefault(this, valueA))
			{
				failer.failFloatDefault(this, "valueA");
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
	public void testObjectDefaultFailMessage() {
		float valueA = 0f;
		try
		{
			if(checker.isFloatDefault(this, valueA))
			{
				failer.failFloatDefault(this, "valueA", "Extra info goes here");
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
	public void testObjectNullNoFail() {
		Float referenceA = null;
		if(checker.isFloatDefault(this, referenceA))
		{
			failer.failFloatDefault(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	@Test
	public void testObjectNotDefaultNoFail() {
		float valueA = 1f;
		if(checker.isFloatDefault(this, valueA))
		{
			failer.failFloatDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectChangedDefaultFail() {
		float valueA = 1f;
		checker.setFloatDefault(valueA);
		try
		{
			if(checker.isFloatDefault(this, valueA))
			{
				failer.failFloatDefault(this, "valueA");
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

*FloatDefaultTest.testObjectChangedDefaultFail: Float 'valueA'(1.0) is default(1.0).*

*FloatDefaultTest.testObjectDefaultFailMessage: Float 'valueA'(0.0) is default(0.0). Extra info goes here.*

*FloatDefaultTest.testObjectDefaultFailNoMessage: Float 'valueA'(0.0) is default(0.0).*