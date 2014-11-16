[BooleanValueNotEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/booleans/BooleanValueNotEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testBooleanNotEqualsFailNoMessage() {
		Boolean referenceA = Boolean.FALSE;
		Boolean referenceB = Boolean.TRUE;
		try
		{
			if(checker.isBooleanNotEquals(this, referenceA, referenceB))
			{
				failer.failBooleanNotEquals(this, "referenceA", "referenceB");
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
	public void testBooleanNotEqualsFailMessage() {
		Boolean referenceA = Boolean.TRUE;
		Boolean referenceB = Boolean.FALSE;
		try
		{
			if(checker.isBooleanNotEquals(this, referenceA, referenceB))
			{
				failer.failBooleanNotEquals(this, "referenceA", "referenceB", "Extra info goes here");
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
	public void testBooleanNotEqualsNoFail() {
		Boolean referenceA = Boolean.TRUE;
		Boolean referenceB = referenceA;
		if(checker.isBooleanNotEquals(this, referenceA, referenceB))
		{
			failer.failBooleanNotEquals(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the not-equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*BooleanNotEqualsTest.testBooleanNotEqualsFailNoMessage: Boolean 'referenceA'(false) is NOT equal to Boolean 'referenceB'(true).
BooleanNotEqualsTest.testBooleanNotEqualsFailMessage: Boolean 'referenceA'(true) is NOT equal to Boolean 'referenceB'(false). Extra info goes here.*
