[DoubleDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/doubles/DoubleDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectDefaultFailNoMessage() {
		double valueA = 0d;
		try
		{
			if(checker.isDoubleDefault(this, valueA))
			{
				failer.failDoubleDefault(this, "valueA");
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
		double valueA = 0d;
		try
		{
			if(checker.isDoubleDefault(this, valueA))
			{
				failer.failDoubleDefault(this, "valueA", "Extra info goes here");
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
		Double referenceA = null;
		if(checker.isDoubleDefault(this, referenceA))
		{
			failer.failDoubleDefault(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	@Test
	public void testObjectNotDefaultNoFail() {
		double valueA = 1d;
		if(checker.isDoubleDefault(this, valueA))
		{
			failer.failDoubleDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectChangedDefaultFail() {
		double valueA = 1d;
		checker.setDoubleDefault(valueA);
		try
		{
			if(checker.isDoubleDefault(this, valueA))
			{
				failer.failDoubleDefault(this, "valueA");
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

*DoubleDefaultTest.testObjectChangedDefaultFail: Double 'valueA'(1.0) is default(1.0).*

*DoubleDefaultTest.testObjectDefaultFailMessage: Double 'valueA'(0.0) is default(0.0). Extra info goes here.*

*DoubleDefaultTest.testObjectDefaultFailNoMessage: Double 'valueA'(0.0) is default(0.0).*
