[DoubleNotDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/doubles/DoubleNotDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotDefaultFailNoMessage() {
		double valueA = 1d;
		try
		{
			if(checker.isDoubleNotDefault(this, valueA))
			{
				failer.failDoubleNotDefault(this, "valueA");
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
		double valueA = 1d;
		try
		{
			if(checker.isDoubleNotDefault(this, valueA))
			{
				failer.failDoubleNotDefault(this, "valueA", "Extra info goes here");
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
		Double referenceA = null;
		try
		{
			if(checker.isDoubleNotDefault(this, referenceA))
			{
				failer.failDoubleNotDefault(this, "referenceA");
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
		double valueA = 0d;
		if(checker.isDoubleNotDefault(this, valueA))
		{
			failer.failDoubleNotDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testObjectDefaultChangedNoFail() {
		double valueA = 1d;
		checker.setDoubleDefault(valueA);
		if(checker.isDoubleNotDefault(this, valueA))
		{
			failer.failDoubleNotDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*DoubleNotDefaultTest.testObjectNotDefaultFailNoMessage: Double 'valueA'(1.0) is NOT default(0.0).*

*DoubleNotDefaultTest.testObjectNotDefaultFailMessage: Double 'valueA'(1.0) is NOT default(0.0). Extra info goes here.*

*DoubleNotDefaultTest.testObjectNullFail: Double 'referenceA'(null) is NOT default(0.0).*
