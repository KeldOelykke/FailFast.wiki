[FloatSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/floats/FloatSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectSameFailNoMessage() {
		Float referenceA = null;
		Float referenceB = null;
		try
		{
			if(checker.isFloatSame(this, referenceA, referenceB))
			{
				failer.failFloatSame(this, "referenceA", "referenceB");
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
	public void testObjectSameFailMessage() {
		Float referenceA = new Float(1f);
		Float referenceB = referenceA;
		try
		{
			if(checker.isFloatSame(this, referenceA, referenceB))
			{
				failer.failFloatSame(this, "referenceA", "referenceB", "Extra info goes here");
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
	public void testObjectSameNoFail() {
		Float referenceA = new Float(1f);
		Float referenceB = new Float(1f); // A & B not same reference, but they are equals 
		if(checker.isFloatSame(this, referenceA, referenceB))
		{
			failer.failFloatSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*FloatSameTest.testObjectSameFailNoMessage: Float 'referenceA'(null) is same as Float 'referenceB'(null).*

*FloatSameTest.testObjectSameFailMessage: Float 'referenceA'(1.0) is same as Float 'referenceB'(1.0). Extra info goes here.*