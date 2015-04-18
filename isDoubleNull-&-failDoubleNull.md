[DoubleNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/doubles/DoubleNullTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNullFailNoMessage() {
		Double referenceNull = null;
		try
		{
			if(checker.isDoubleNull(this, referenceNull))
			{
				failer.failDoubleNull(this, "referenceNull");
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
		Double referenceNull = null;
		try
		{
			if(checker.isDoubleNull(this, referenceNull))
			{
				failer.failDoubleNull(this, "referenceNull", "Extra info goes here");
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
		Double referenceNotNull = new Double(0d);
		if(checker.isDoubleNull(this, referenceNotNull))
		{
			failer.failDoubleNull(this, "referenceNotNull");
		}
		assertTrue("Expected referenceNotNull to pass the null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*DoubleNullTest.testObjectNullFailNoMessage: Double 'referenceNull'(null) is null.*

*DoubleNullTest.testObjectNullFailMessage: Double 'referenceNull'(null) is null. Extra info goes here.*
