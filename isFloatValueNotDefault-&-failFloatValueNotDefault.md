[FloatValueNotDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/floats/FloatValueNotDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testFloatValueNotDefaultFailNoMessage() {
		float valueA = 1f;
		try
		{
			if(checker.isFloatValueNotDefault(this, valueA))
			{
				failer.failFloatValueNotDefault(this, "valueA");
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
	public void testFloatValueNotDefaultFailMessage() {
		float valueA = 1f;
		try
		{
			if(checker.isFloatValueNotDefault(this, valueA))
			{
				failer.failFloatValueNotDefault(this, "valueA", "Extra info goes here");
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
	public void testFloatValueDefaultNoFail() {
		float valueA = 0f;
		if(checker.isFloatValueNotDefault(this, valueA))
		{
			failer.failFloatValueNotDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testFloatValueDefaultChangedNoFail() {
		float valueA = 1f;
		checker.setFloatValueDefault(valueA);
		if(checker.isFloatValueNotDefault(this, valueA))
		{
			failer.failFloatValueNotDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*FloatValueNotDefaultTest.testFloatValueNotDefaultFailMessage: boolean 'valueA'(1.0) is NOT default(0.0). Extra info goes here.*

*FloatValueNotDefaultTest.testFloatValueNotDefaultFailNoMessage: float 'valueA'(1.0) is NOT default(0.0).*
