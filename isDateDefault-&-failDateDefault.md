[DateDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/dates/DateDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectDefaultFailNoMessage() {
		Date valueA = new Date(0);
		try
		{
			if(checker.isDateDefault(this, valueA))
			{
				failer.failDateDefault(this, "valueA");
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
		Date valueA = new Date(0);
		try
		{
			if(checker.isDateDefault(this, valueA))
			{
				failer.failDateDefault(this, "valueA", "Extra info goes here");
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
		Date referenceA = null;
		if(checker.isDateDefault(this, referenceA))
		{
			failer.failDateDefault(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	@Test
	public void testObjectNotDefaultNoFail() {
		Date valueA = new Date(1000);
		if(checker.isDateDefault(this, valueA))
		{
			failer.failDateDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectChangedDefaultFail() {
		Date valueA = new Date(1000);
		checker.setDateDefault(valueA);
		try
		{
			if(checker.isDateDefault(this, valueA))
			{
				failer.failDateDefault(this, "valueA");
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

*DateDefaultTest.testObjectChangedDefaultFail: Date 'valueA'(Thu Jan 01 01:00:01 CET 1970) is default(Thu Jan 01 01:00:01 CET 1970).*

*DateDefaultTest.testObjectDefaultFailMessage: Date 'valueA'(Thu Jan 01 01:00:00 CET 1970) is default(Thu Jan 01 01:00:00 CET 1970). Extra info goes here.*

*DateDefaultTest.testObjectDefaultFailNoMessage: Date 'valueA'(Thu Jan 01 01:00:00 CET 1970) is default(Thu Jan 01 01:00:00 CET 1970).*