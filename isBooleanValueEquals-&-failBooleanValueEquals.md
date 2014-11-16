[BooleanValueEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/booleans/BooleanValueEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testBooleanEqualsFailNoMessage() {
		Boolean referenceA = Boolean.FALSE;
		Boolean referenceB = referenceA;
		try
		{
			if(checker.isBooleanEquals(this, referenceA, referenceB))
			{
				failer.failBooleanEquals(this, "referenceA", "referenceB");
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
	public void testBooleanEqualsFailMessage() {
		Boolean referenceA = Boolean.TRUE;
		Boolean referenceB = referenceA;
		try
		{
			if(checker.isBooleanEquals(this, referenceA, referenceB))
			{
				failer.failBooleanEquals(this, "referenceA", "referenceB", "Extra info goes here");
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
	public void testBooleanEqualsNoFail() {
		Boolean referenceA = Boolean.TRUE;
		Boolean referenceB = !referenceA;
		if(checker.isBooleanEquals(this, referenceA, referenceB))
		{
			failer.failBooleanEquals(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}


***

*BooleanEqualsTest.testBooleanEqualsFailNoMessage: Boolean 'referenceA'(false) is equal to Boolean 'referenceB'(false).
BooleanEqualsTest.testBooleanEqualsFailMessage: Boolean 'referenceA'(true) is equal to Boolean 'referenceB'(true). Extra info goes here.*

