[FloatInsideTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/floats/FloatInsideTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNullFailNoMessage() {
		Float referenceNull = null;
		try
		{
			if(checker.isFloatNull(this, referenceNull))
			{
				failer.failFloatNull(this, "referenceNull");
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
		Float referenceNull = null;
		try
		{
			if(checker.isFloatNull(this, referenceNull))
			{
				failer.failFloatNull(this, "referenceNull", "Extra info goes here");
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
		Float referenceNotNull = new Float(0f);
		if(checker.isFloatNull(this, referenceNotNull))
		{
			failer.failFloatNull(this, "referenceNotNull");
		}
		assertTrue("Expected referenceNotNull to pass the null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*FloatNullTest.testObjectNullFailNoMessage: Float 'referenceNull'(null) is null.*

*FloatNullTest.testObjectNullFailMessage: Float 'referenceNull'(null) is null. Extra info goes here.*