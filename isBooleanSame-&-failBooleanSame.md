[BooleanSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/booleans/BooleanSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testBooleanSameFailNoMessage() {
		Boolean referenceA = null;
		Boolean referenceB = null;
		try
		{
			if(checker.isBooleanSame(this, referenceA, referenceB))
			{
				failer.failBooleanSame(this, "referenceA", "referenceB");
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
	public void testBooleanSameFailMessage() {
		Boolean referenceA = new Boolean(true);
		Boolean referenceB = referenceA;
		try
		{
			if(checker.isBooleanSame(this, referenceA, referenceB))
			{
				failer.failBooleanSame(this, "referenceA", "referenceB", "Extra info goes here");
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
	public void testBooleanSameNoFail() {
		Boolean referenceA = new Boolean(true);
		Boolean referenceB = new Boolean(true); // A & B not same reference, but they are equals 
		if(checker.isBooleanSame(this, referenceA, referenceB))
		{
			failer.failBooleanSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*BooleanSameTest.testBooleanSameFailMessage: Boolean 'referenceA'(true) is same as Boolean 'referenceB'(true). Extra info goes here.*

*BooleanSameTest.testBooleanSameFailNoMessage: Boolean 'referenceA'(null) is same as Boolean 'referenceB'(null).*
