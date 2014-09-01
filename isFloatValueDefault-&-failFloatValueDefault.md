[FloatValueDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/floats/FloatValueDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testFloatValueDefaultFailNoMessage() {
		float valueA = 0f;
		try
		{
			if(checker.isFloatValueDefault(this, valueA))
			{
				failer.failFloatValueDefault(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testFloatValueDefaultFailMessage() {
		float valueA = 0f;
		try
		{
			if(checker.isFloatValueDefault(this, valueA))
			{
				failer.failFloatValueDefault(this, "valueA", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testFloatValueNotDefaultNoFail() {
		float valueA = 1f;
		if(checker.isFloatValueDefault(this, valueA))
		{
			failer.failFloatValueDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testFloatValueChangedDefaultFail() {
		float valueA = 1f;
		checker.setFloatValueDefault(valueA);
		try
		{
			if(checker.isFloatValueDefault(this, valueA))
			{
				failer.failFloatValueDefault(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}