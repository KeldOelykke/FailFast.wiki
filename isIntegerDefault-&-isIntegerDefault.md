[IntegerDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/integers/IntegerDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectDefaultFailNoMessage() {
		int valueA = 0;
		try
		{
			if(checker.isIntegerDefault(this, valueA))
			{
				failer.failIntegerDefault(this, "valueA");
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
		int valueA = 0;
		try
		{
			if(checker.isIntegerDefault(this, valueA))
			{
				failer.failIntegerDefault(this, "valueA", "Extra info goes here");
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
		Integer referenceA = null;
		if(checker.isIntegerDefault(this, referenceA))
		{
			failer.failIntegerDefault(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	@Test
	public void testObjectNotDefaultNoFail() {
		int valueA = 1;
		if(checker.isIntegerDefault(this, valueA))
		{
			failer.failIntegerDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectChangedDefaultFail() {
		int valueA = 1;
		checker.setIntegerDefault(valueA);
		try
		{
			if(checker.isIntegerDefault(this, valueA))
			{
				failer.failIntegerDefault(this, "valueA");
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

*IntegerDefaultTest.testObjectChangedDefaultFail: Integer 'valueA'(1) is default(1).*

*IntegerDefaultTest.testObjectDefaultFailMessage: Integer 'valueA'(0) is default(0). Extra info goes here.*

*IntegerDefaultTest.testObjectDefaultFailNoMessage: Integer 'valueA'(0) is default(0).*