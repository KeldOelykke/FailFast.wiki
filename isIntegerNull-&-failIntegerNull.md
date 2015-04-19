[IntegerNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/integers/IntegerNullTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNullFailNoMessage() {
		Integer referenceNull = null;
		try
		{
			if(checker.isIntegerNull(this, referenceNull))
			{
				failer.failIntegerNull(this, "referenceNull");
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
	public void testObjectNullFailMessage() {
		Integer referenceNull = null;
		try
		{
			if(checker.isIntegerNull(this, referenceNull))
			{
				failer.failIntegerNull(this, "referenceNull", "Extra info goes here");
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
	public void testObjectNotNullNoFail() {
		Integer referenceNotNull = new Integer(0);
		if(checker.isIntegerNull(this, referenceNotNull))
		{
			failer.failIntegerNull(this, "referenceNotNull");
		}
		assertTrue("Expected referenceNotNull to pass the null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*IntegerNullTest.testObjectNullFailNoMessage: Integer 'referenceNull'(null) is null.*

*IntegerNullTest.testObjectNullFailMessage: Integer 'referenceNull'(null) is null. Extra info goes here.*