[IntegerNotDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/integers/IntegerNotDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotDefaultFailNoMessage() {
		int valueA = 1;
		try
		{
			if(checker.isIntegerNotDefault(this, valueA))
			{
				failer.failIntegerNotDefault(this, "valueA");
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
		int valueA = 1;
		try
		{
			if(checker.isIntegerNotDefault(this, valueA))
			{
				failer.failIntegerNotDefault(this, "valueA", "Extra info goes here");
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
		Integer referenceA = null;
		try
		{
			if(checker.isIntegerNotDefault(this, referenceA))
			{
				failer.failIntegerNotDefault(this, "referenceA");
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
		int valueA = 0;
		if(checker.isIntegerNotDefault(this, valueA))
		{
			failer.failIntegerNotDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testObjectDefaultChangedNoFail() {
		int valueA = 1;
		checker.setIntegerDefault(valueA);
		if(checker.isIntegerNotDefault(this, valueA))
		{
			failer.failIntegerNotDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*IntegerNotDefaultTest.testObjectNotDefaultFailNoMessage: Integer 'valueA'(1) is NOT default(0).*

*IntegerNotDefaultTest.testObjectNotDefaultFailMessage: Integer 'valueA'(1) is NOT default(0). Extra info goes here.*

*IntegerNotDefaultTest.testObjectNullFail: Integer 'referenceA'(null) is NOT default(0).*