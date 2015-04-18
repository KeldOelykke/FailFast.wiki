[DoubleNotNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/doubles/DoubleNotNullTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotNullFailNoMessage() {
		Double referenceNotNull = new Double(0f);
		try
		{
			if(checker.isDoubleNotNull(this, referenceNotNull))
			{
				failer.failDoubleNotNull(this, "referenceNotNull");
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
		Double referenceNotNull = new Double(0f);
		try
		{
			if(checker.isDoubleNotNull(this, referenceNotNull))
			{
				failer.failDoubleNotNull(this, "referenceNotNull", "Extra info goes here");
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
		Double referenceNull = null;
		if(checker.isDoubleNotNull(this, referenceNull))
		{
			failer.failDoubleNotNull(this, "referenceNull");
		}
		assertTrue("Expected referenceNull to pass the not-null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*DoubleNotNullTest.testObjectNotNullFailNoMessage: Double 'referenceNotNull'(0.0) is NOT null.*

*DoubleNotNullTest.testObjectNotNullFailMessage: Double 'referenceNotNull'(0.0) is NOT null. Extra info goes here.*
