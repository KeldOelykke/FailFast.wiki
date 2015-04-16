[FloatNotSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/floats/FloatNotSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotSameFailNoMessage() {
		Float referenceA = null;
		Float referenceB = new Float(1f);
		try
		{
			if(checker.isFloatNotSame(this, referenceA, referenceB))
			{
				failer.failFloatNotSame(this, "referenceA", "referenceB");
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
	public void testObjectNotSameFailMessage() {
		Float referenceA = new Float(0f);
		Float referenceB = new Float(0f);
		try
		{
			if(checker.isFloatNotSame(this, referenceA, referenceB))
			{
				failer.failFloatNotSame(this, "referenceA", "referenceB", "Extra info goes here");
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
	public void testObjectNotSameNoFail() {
		Float referenceA = Float.MAX_VALUE;
		Float referenceB = referenceA;
		if(checker.isFloatNotSame(this, referenceA, referenceB))
		{
			failer.failFloatNotSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the not-same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*FloatNotSameTest.testObjectNotSameFailMessage: Float 'referenceA'(0.0) is NOT same as Float 'referenceB'(0.0). Extra info goes here.*

*FloatNotSameTest.testObjectNotSameFailNoMessage: Float 'referenceA'(null) is NOT same as Float 'referenceB'(1.0).*