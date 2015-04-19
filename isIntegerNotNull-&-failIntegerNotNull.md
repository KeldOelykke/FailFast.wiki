[IntegerNotNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/integers/IntegerNotNullTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotNullFailNoMessage() {
		Integer referenceNotNull = new Integer(0);
		try
		{
			if(checker.isIntegerNotNull(this, referenceNotNull))
			{
				failer.failIntegerNotNull(this, "referenceNotNull");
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
	public void testObjectNotNullFailMessage() {
		Integer referenceNotNull = new Integer(0);
		try
		{
			if(checker.isIntegerNotNull(this, referenceNotNull))
			{
				failer.failIntegerNotNull(this, "referenceNotNull", "Extra info goes here");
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
		Integer referenceNull = null;
		if(checker.isIntegerNotNull(this, referenceNull))
		{
			failer.failIntegerNotNull(this, "referenceNull");
		}
		assertTrue("Expected referenceNull to pass the not-null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*IntegerNotNullTest.testObjectNotNullFailNoMessage: Integer 'referenceNotNull'(0) is NOT null.*

*IntegerNotNullTest.testObjectNotNullFailMessage: Integer 'referenceNotNull'(0) is NOT null. Extra info goes here.*