[FloatNotDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/floats/FloatNotDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotDefaultFailNoMessage() {
		float valueA = 1f;
		try
		{
			if(checker.isFloatNotDefault(this, valueA))
			{
				failer.failFloatNotDefault(this, "valueA");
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
	public void testObjectNotDefaultFailMessage() {
		float valueA = 1f;
		try
		{
			if(checker.isFloatNotDefault(this, valueA))
			{
				failer.failFloatNotDefault(this, "valueA", "Extra info goes here");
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
	public void testObjectNullFail() {
		Float referenceA = null;
		try
		{
			if(checker.isFloatNotDefault(this, referenceA))
			{
				failer.failFloatNotDefault(this, "referenceA");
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
	public void testObjectDefaultNoFail() {
		float valueA = 0f;
		if(checker.isFloatNotDefault(this, valueA))
		{
			failer.failFloatNotDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testObjectDefaultChangedNoFail() {
		float valueA = 1f;
		checker.setFloatDefault(valueA);
		if(checker.isFloatNotDefault(this, valueA))
		{
			failer.failFloatNotDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*FloatNotDefaultTest.testObjectNotDefaultFailNoMessage: Float 'valueA'(1.0) is NOT default(0.0).*

*FloatNotDefaultTest.testObjectNotDefaultFailMessage: Float 'valueA'(1.0) is NOT default(0.0). Extra info goes here.*

*FloatNotDefaultTest.testObjectNullFail: Float 'referenceA'(null) is NOT default(0.0).*