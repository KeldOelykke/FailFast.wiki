[FloatNotNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/floats/FloatNotNullTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotNullFailNoMessage() {
		Float referenceNotNull = new Float(0f);
		try
		{
			if(checker.isFloatNotNull(this, referenceNotNull))
			{
				failer.failFloatNotNull(this, "referenceNotNull");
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
		Float referenceNotNull = new Float(0f);
		try
		{
			if(checker.isFloatNotNull(this, referenceNotNull))
			{
				failer.failFloatNotNull(this, "referenceNotNull", "Extra info goes here");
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
		Float referenceNull = null;
		if(checker.isFloatNotNull(this, referenceNull))
		{
			failer.failFloatNotNull(this, "referenceNull");
		}
		assertTrue("Expected referenceNull to pass the not-null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*FloatNotNullTest.testObjectNotNullFailNoMessage: Float 'referenceNotNull'(0.0) is NOT null.*

*FloatNotNullTest.testObjectNotNullFailMessage: Float 'referenceNotNull'(0.0) is NOT null. Extra info goes here.*